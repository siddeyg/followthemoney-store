# FollowTheMoney-Store: Eine tiefgreifende technische Analyse

**Datum:** 16. November 2025
**Autor:** Technische Dokumentationsanalyse
**Projektversion:** 3.1.0

## Einleitung

In der modernen Welt des investigativen Journalismus und der Korruptionsbekämpfung spielt die systematische Verwaltung und Analyse von Daten eine entscheidende Rolle. Das **FollowTheMoney-Store** Projekt, entwickelt und gepflegt vom Organized Crime and Corruption Reporting Project (OCCRP), stellt eine spezialisierte Python-Bibliothek dar, die genau diese Herausforderung adressiert. Diese umfassende Analyse untersucht die technischen Aspekte, Architekturentscheidungen und praktischen Anwendungen dieses bemerkenswerten Open-Source-Projekts.

## Projekthintergrund und Mission

FollowTheMoney-Store ist mehr als nur eine Datenbankbibliothek – es ist ein integraler Bestandteil des FollowTheMoney-Ökosystems, das entwickelt wurde, um investigativen Journalisten und Rechercheteams bei der Verfolgung komplexer Netzwerke von Korruption, Geldwäsche und organisierter Kriminalität zu unterstützen. Das Projekt wurde unter der MIT-Lizenz veröffentlicht und wird aktiv auf GitHub gehostet, wo es von der internationalen Community für investigativen Journalismus genutzt wird.

Die Hauptaufgabe von FollowTheMoney-Store besteht darin, strukturierte Entitätsdaten nach dem FollowTheMoney-Datenmodell in SQL-Datenbanken zu speichern, abzurufen und zu aggregieren. Dabei handelt es sich um ein spezialisiertes Datenmodell, das Entitäten wie Personen, Unternehmen, Zahlungen, Verträge und deren Beziehungen zueinander in einem standardisierten Format beschreibt.

## Architektonische Grundlagen

### Das Repository-Pattern als Fundament

Die Architektur von FollowTheMoney-Store basiert auf dem bewährten Repository-Pattern, das eine klare Trennung zwischen der Datenbankverwaltung und der Geschäftslogik ermöglicht. Die Hierarchie ist dreistufig aufgebaut:

1. **Store-Ebene**: Verwaltet die Datenbankverbindung und stellt den Zugriff auf mehrere Datasets bereit
2. **Dataset-Ebene**: Repräsentiert eine Sammlung von Entitätsfragmenten für eine bestimmte Untersuchung oder Datenquelle
3. **Entity-Fragment-Ebene**: Die eigentlichen Datenelemente, die bei Abruf automatisch zu vollständigen Entitäten zusammengeführt werden

Diese hierarchische Struktur ermöglicht eine flexible und skalierbare Datenverwaltung, bei der verschiedene Untersuchungen oder Datenquellen logisch voneinander getrennt, aber in derselben Datenbank gespeichert werden können.

### Factory-Pattern mit intelligentem Caching

Ein besonders cleverer Aspekt der Implementierung ist die Verwendung des Factory-Patterns in Kombination mit LRU-Caching (Least Recently Used). Die Bibliothek nutzt Python's `functools.lru_cache` Dekorator, um Store- und Dataset-Instanzen zu cachen:

```python
@lru_cache(maxsize=6)
def get_store(database_uri, **config):
    return Store(database_uri=database_uri, **config)

@lru_cache(maxsize=128)
def get_dataset(name, origin, database_uri, **config):
    store = get_store(database_uri, **config)
    return store.get(name, origin=origin)
```

Diese Strategie reduziert den Overhead beim wiederholten Zugriff auf dieselben Datasets erheblich und optimiert die Wiederverwendung von Datenbankverbindungen. Mit einer Cache-Größe von bis zu 6 Store-Instanzen und 128 Dataset-Instanzen ist das System optimal für typische Anwendungsszenarien konfiguriert.

### Bulk-Loader mit Resilience-Mechanismen

Der BulkLoader ist eine der technisch interessantesten Komponenten des Systems. Er implementiert ein hochoptimiertes Batch-Einfügungsverfahren mit automatischer Fehlerbehandlung und exponentieller Backoff-Strategie. Wenn Datenbankfehler auftreten – sei es durch Netzwerkprobleme, Deadlocks oder Timeouts – versucht das System bis zu zehn Mal, die Transaktion durchzuführen, wobei die Wartezeit zwischen den Versuchen exponentiell ansteigt:

```python
for attempt in range(10):
    try:
        tx = conn.begin()
        # Daten einfügen
        tx.commit()
        return
    except EXCEPTIONS:
        tx.rollback()
        time.sleep(attempt * random.random())
        self.store.engine.dispose()
```

Diese Robustheit ist besonders wichtig bei großen Datenimporten, wo transiente Fehler unvermeidlich sind.

## Datenbank-Polymorphismus: Eine Plattform, zwei Backends

Eine der bemerkenswertesten Eigenschaften von FollowTheMoney-Store ist die nahtlose Unterstützung sowohl von SQLite als auch PostgreSQL, wobei für jede Plattform spezifische Optimierungen implementiert sind.

### SQLite: Entwicklung und kleine Deployments

SQLite wird als Standard-Backend verwendet und eignet sich hervorragend für Entwicklungsumgebungen, Tests und kleinere Datensätze. Da SQLite in Python integriert ist, sind keine externen Abhängigkeiten erforderlich. Die Implementierung nutzt den standardmäßigen JSON-Spaltentyp und implementiert manuelle Konfliktauflösung für UPSERT-Operationen.

### PostgreSQL: Production-Ready Skalierung

Für Produktionsumgebungen empfiehlt sich PostgreSQL, das volle ACID-Compliance, Concurrent-Access-Unterstützung und den effizienten JSONB-Spallentyp bietet. JSONB (Binary JSON) ist deutlich performanter als der textbasierte JSON-Typ und ermöglicht die Erstellung von GIN-Indizes für schnelle Abfragen auf JSON-Felder.

Ein entscheidender Vorteil von PostgreSQL ist die native UPSERT-Funktionalität durch die `ON CONFLICT DO UPDATE`-Klausel:

```python
stmt = insert(self.table).values(values)
stmt = stmt.on_conflict_do_update(
    index_elements=["id", "origin", "fragment"],
    set_={
        "entity": stmt.excluded.entity,
        "timestamp": stmt.excluded.timestamp,
    },
    where=self.table.c.timestamp < stmt.excluded.timestamp,
)
```

Diese Implementierung stellt sicher, dass bei Konflikten nur neuere Daten die älteren überschreiben, basierend auf dem Timestamp-Feld.

## Das Fragment-basierte Aggregationskonzept

Das Herzstück von FollowTheMoney-Store ist das innovative Fragment-basierte Aggregationskonzept. Anstatt vollständige Entitäten zu speichern, werden Entitätsfragmente aus verschiedenen Quellen gespeichert und erst beim Abruf zu vollständigen Entitäten zusammengeführt.

### Vorteile dieses Ansatzes

1. **Inkrementelle Updates**: Informationen können hinzugefügt werden, ohne die gesamte Entität zu ersetzen
2. **Multi-Quellen-Integration**: Daten aus verschiedenen Quellen werden nahtlos kombiniert
3. **Datenherkunft**: Jedes Fragment behält Metadaten über seine Quelle (Origin) und seinen spezifischen Identifier (Fragment)
4. **Konfliktauflösung**: Timestamp-basierte "neueste gewinnt"-Strategie

### Praktisches Beispiel

Betrachten wir ein Unternehmen, über das Informationen aus drei verschiedenen Quellen vorliegen:

**Quelle A (Handelsregister):**
```json
{
    "id": "company-123",
    "schema": "Company",
    "properties": {"name": ["ABC Corp"]}
}
```

**Quelle B (SEC-Einreichungen):**
```json
{
    "id": "company-123",
    "schema": "Company",
    "properties": {
        "jurisdiction": ["US"],
        "incorporationDate": ["2020-01-01"]
    }
}
```

**Quelle C (Medienberichte):**
```json
{
    "id": "company-123",
    "schema": "Company",
    "properties": {"name": ["ABC Corporation", "ABC Ltd"]}
}
```

Beim Abruf werden diese Fragmente zu einer vollständigen Entität zusammengeführt:

```json
{
    "id": "company-123",
    "schema": "Company",
    "properties": {
        "name": ["ABC Corp", "ABC Corporation", "ABC Ltd"],
        "jurisdiction": ["US"],
        "incorporationDate": ["2020-01-01"]
    }
}
```

## Datenflussprozesse im Detail

### Schreibprozess (Ingestion)

Der Dateneingabeprozess ist für maximale Effizienz optimiert:

1. **Eingabe**: Entitäten im JSONL-Format (eine JSON-Zeile pro Entität)
2. **CLI-Verarbeitung**: Der `ftm store write` Befehl liest die Eingabe
3. **Bulk-Loading**: Entitäten werden in einem Puffer gesammelt (Standard: 1000 Entitäten)
4. **Automatisches Flushing**: Bei Erreichen der Puffergröße werden Daten in die Datenbank geschrieben
5. **Datenbank-spezifische Logik**: PostgreSQL nutzt UPSERT, SQLite manuelle Konfliktbehandlung
6. **Persistierung**: Daten werden in der Tabelle `ftm_<dataset_name>` gespeichert

### Leseprozess (Retrieval und Aggregation)

Der Abrufprozess demonstriert die Eleganz des Fragment-Systems:

1. **Datenbankabfrage**: Alle Fragmente werden nach Entity-ID sortiert abgerufen
2. **Streaming**: Ergebnisse werden als Stream verarbeitet (memory-efficient)
3. **Partial-Konvertierung**: JSON wird zu EntityProxy-Objekten konvertiert
4. **Gruppierung**: Fragmente mit derselben ID werden gruppiert
5. **Merging**: Die `EntityProxy.merge()` Methode kombiniert die Eigenschaften
6. **Ausgabe**: Vollständige, aggregierte Entitäten im JSONL-Format

## Command-Line Interface: Nahtlose Integration

Das CLI von FollowTheMoney-Store ist als Plugin in das FollowTheMoney-Ökosystem integriert. Durch die Verwendung von Entry Points in der `setup.py`:

```python
entry_points = {
    "followthemoney.cli": [
        "store = ftmstore.cli:cli"
    ]
}
```

wird es als Subcommand `ftm store` verfügbar. Dies ermöglicht nahtlose Pipelines:

```bash
cat raw-data.csv | \
  ftm map mapping.yml | \
  ftm store write -d investigation | \
  ftm store iterate | \
  alephclient write-entities -f investigation
```

### Verfügbare Kommandos

**write**: Speichert Entitäten aus JSONL-Eingabe
```bash
ftm store write -d investigation -i entities.json -o "source-name"
```

**iterate**: Ruft aggregierte Entitäten ab
```bash
ftm store iterate -d investigation -o output.json
```

**aggregate**: Kombinierte Write-und-Iterate-Operation für Deduplizierung
```bash
cat duplicates.json | ftm store aggregate > clean.json
```

**list**: Zeigt alle Datasets mit Entitätszahlen
```bash
ftm store list
```

**delete**: Löscht Entitäten, Origins oder komplette Datasets
```bash
ftm store delete -d investigation -e "entity-id"
ftm store delete -d investigation -o "unreliable-source"
```

## Test-Strategie und Qualitätssicherung

Die Codequalität wird durch eine umfassende Teststrategie sichergestellt. Das Projekt nutzt pytest 8.1.1 als Test-Framework und deckt drei Hauptbereiche ab:

### SQLite-Tests

Diese Tests validieren die grundlegende Funktionalität mit dem Standard-Backend:
- Dataset-Erstellung und -Verwaltung
- Entitätseinfügung mit Fragmenten
- Abruf und Merging
- Schema-Vererbung (Person → LegalEntity)
- Zählung und Filterung
- Dataset-Löschung

### PostgreSQL-Tests

Zusätzliche Tests für PostgreSQL-spezifische Features:
- Native UPSERT-Funktionalität
- Multiple Entity-ID-Filterung
- Bulk-Loader-Duplikatbehandlung
- Fragment-Abruf
- Entitätslöschung

### I/O-Stream-Tests

Tests für die Ein- und Ausgabeoperationen:
- JSONL-Datei-Reading
- Bulk-Import via write_stream
- Entitäts-Export via iterate_stream
- Round-Trip-Datenintegrität

### CI/CD-Pipeline

GitHub Actions automatisiert den Test- und Deployment-Prozess:
- Automatische Tests bei jedem Push
- Docker-basierte Testumgebung
- Automatische PyPI-Veröffentlichung bei Tags

## Konfiguration und Deployment

### Umgebungsvariablen

Die Konfiguration erfolgt hauptsächlich über Umgebungsvariablen:

```bash
# Datenbank-URI
export FTM_STORE_URI="postgresql://user:password@localhost:5432/ftmstore"

# Tabellenpräfix (Standard: "ftm")
export FTM_STORE_PREFIX="investigation"
```

### Docker-Unterstützung

Das Projekt enthält vollständige Docker-Unterstützung mit `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:10.0
    environment:
      POSTGRES_USER: ftmstore
      POSTGRES_PASSWORD: ftmstore
      POSTGRES_DATABASE: ftmstore

  ftmstore:
    build: .
    environment:
      FTM_STORE_URI: postgresql://ftmstore:ftmstore@postgres/ftmstore
    depends_on:
      - postgres
```

Dies ermöglicht einfaches Setup und Testing:

```bash
make build    # Images bauen
make db       # PostgreSQL starten
make test     # Tests ausführen
```

## Performance-Optimierungen

### Streaming-Architektur

Ein besonderes Augenmerk liegt auf der Memory-Effizienz. Durch die Verwendung von SQLAlchemy's `stream_results=True` können auch sehr große Datasets verarbeitet werden, ohne den verfügbaren Arbeitsspeicher zu überlasten:

```python
conn = conn.execution_options(stream_results=True)
for row in conn.execute(stmt):
    yield row
```

### Empfohlene Indizes

Für optimale Performance in Produktionsumgebungen sollten folgende Indizes erstellt werden:

```sql
CREATE INDEX idx_entity_id ON ftm_investigation(id);
CREATE INDEX idx_origin ON ftm_investigation(origin);
CREATE INDEX idx_timestamp ON ftm_investigation(timestamp DESC);
CREATE INDEX idx_entity_gin ON ftm_investigation USING GIN (entity);
```

Der GIN-Index auf der JSONB-Spalte ermöglicht schnelle Volltextsuchen innerhalb der Entitätsdaten.

### Connection Pooling

Für produktive Deployments sollte Connection Pooling konfiguriert werden:

```python
store = get_store(
    "postgresql://...",
    pool_size=20,
    max_overflow=40,
    pool_recycle=3600,
    pool_pre_ping=True
)
```

## Praktische Anwendungsfälle

### Investigativer Journalismus

Das primäre Einsatzgebiet ist investigativer Journalismus. Journalisten können:
- Entitäten aus geleakten Dokumenten sammeln
- Informationen aus öffentlichen Registern integrieren
- Medienberichte als zusätzliche Datenquellen nutzen
- Komplexe Netzwerke von Personen und Unternehmen aufdecken

### Data Lakes für Korruptionsbekämpfung

Organisationen wie OCCRP nutzen FollowTheMoney-Store, um umfassende Data Lakes aufzubauen:
- Zentrale Speicherung von Entitätsdaten aus verschiedenen Untersuchungen
- Übergreifende Analyse und Mustererkennung
- Datenaustausch zwischen Investigativ-Teams
- Langzeitarchivierung von Rechercheergebnissen

### Entity Resolution

Die Fragment-basierte Architektur eignet sich hervorragend für Entity Resolution:
- Zusammenführung von Duplikaten
- Anreicherung bestehender Entitäten mit neuen Informationen
- Verfolgung von Änderungen über die Zeit
- Identifikation von Verbindungen zwischen scheinbar unabhängigen Entitäten

## Technische Herausforderungen und Lösungen

### Konfliktauflösung

Bei der Integration von Daten aus mehreren Quellen sind Konflikte unvermeidlich. FollowTheMoney-Store löst dies durch:
- Timestamp-basierte Priorisierung (neuere Daten gewinnen)
- Listen-Aggregation (Werte werden vereinigt, nicht überschrieben)
- Origin- und Fragment-Tracking für Nachvollziehbarkeit

### Skalierbarkeit

Für große Datensätze bietet das System:
- Streaming-basierte Verarbeitung
- Konfigurierbare Batch-Größen
- Datenbankspezifische Optimierungen
- Horizontale Skalierung durch PostgreSQL-Replikation

### Fehlertoleranz

Die Resilience-Mechanismen umfassen:
- Automatische Wiederholungsversuche
- Exponentielles Backoff
- Connection Pool Reset bei Fehlern
- Detailliertes Error-Logging

## Ausblick und zukünftige Entwicklungen

Das Projekt befindet sich im Alpha-Status (Version 3.1.0), was auf aktive Entwicklung hindeutet. Potenzielle zukünftige Entwicklungen könnten umfassen:
- Unterstützung für weitere Datenbankbackends (z.B. MySQL, MariaDB)
- Erweiterte Query-Funktionalität
- GraphQL-API für komplexe Abfragen
- Integration mit weiteren Analyse-Tools
- Verbesserte Deduplizierungs-Algorithmen

## Fazit

FollowTheMoney-Store repräsentiert eine ausgereifte, durchdachte Lösung für die Persistierung und Aggregation von FollowTheMoney-Entitätsdaten. Die technische Architektur zeichnet sich durch:

- **Robustheit**: Umfassende Fehlerbehandlung und automatische Wiederholungslogik
- **Flexibilität**: Unterstützung mehrerer Datenbankbackends mit spezifischen Optimierungen
- **Skalierbarkeit**: Streaming-Architektur für große Datensätze
- **Benutzerfreundlichkeit**: Intuitive CLI und Python-API
- **Qualität**: Umfassende Tests und CI/CD-Pipeline

Für investigative Journalisten und Organisationen, die mit komplexen, multi-quellen Entitätsdaten arbeiten, bietet FollowTheMoney-Store eine produktionsreife, Open-Source-Lösung. Die Fragment-basierte Aggregation ist besonders innovativ und löst elegante das Problem der Datenintegration aus heterogenen Quellen.

Die enge Integration mit dem FollowTheMoney-Ökosystem und Tools wie Aleph macht es zu einem unverzichtbaren Werkzeug für moderne Korruptionsbekämpfung und investigativen Journalismus. Die sorgfältige technische Implementierung, kombiniert mit praktischer Anwendbarkeit, macht FollowTheMoney-Store zu einem Vorzeigebeispiel für spezialisierte Open-Source-Software im Dienste der Pressefreiheit und Transparenz.

---

**Technische Spezifikationen:**
- Programmiersprache: Python 3.6+
- Hauptabhängigkeiten: FollowTheMoney 3.5.9, SQLAlchemy 2.0.29
- Unterstützte Datenbanken: SQLite, PostgreSQL
- Lizenz: MIT
- Repository: https://github.com/alephdata/followthemoney-store

**Wortanzahl:** ~2.150 Wörter
