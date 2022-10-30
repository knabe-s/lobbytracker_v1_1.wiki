## Dokumentation

### Begriffserklärung

#### Nodes
##### _orig_
Daten aus einem Originaleintrag einer fremden Datenbank; zur Zeit

    - Lobbyregister der Bundestagsverwaltung
    - Parteispenden-Datenbank von Lobbycontrol
    - Nebentätigkeiten-Datenbank von Abgeordnetenwatch

Als Bezeichnung (Label) wird in diesen Einträgen die Original-Schreibweise aus den Quell-Datenbanken eingesetzt.

##### _norm_
Normalisierte Schreibweise

Für unterschiedliche Original-Bezeichnungen, die sich auf die selbe (eindeutige) Entität beziehen, werden Normalformen gebildet und den Original-Bezeichnungen zugeordnet.

#### Schlüssel
##### _typ_
In Abhängigkeit von der Original-Quelle und der Struktur des Datensatzes wird den Original-Einträgen ein Schlüssel "typ" zugewiesen; derzeit:

    - lobbyregister_lobbyist
    - lobbyregister_membership
    - lobbyregister_client
    - lobbyregister_donation
    - lobbypedia_geldgeber
    - a_watch_organisation

### Daten-Pipeline

#### **1. Vorarbeiten mit externen Tools 1/2**
##### _Aufbereiten der Original-Datensätze_
- Angleichen der Schlüsselbezeichnungen und Inhalte
- Hinzufügen und Zuweisen des Schlüssels "typ"
- Hinzufügen der beiden Spalten "graph_id" und "graph_norm_id" mit jeweils dem Stringinhalt "" in jeder Zeile (**Vorgehen und Aufbau noch dokumentieren**)

##### _Normalisieren der Originalbezeichnungen_
- Extrahieren der Originalbezeichnungen aus allen Original-Datensätzen
- Ermitteln der Normalformen unter Einsatz von Algorithmen (aktuell: "key collision" + "Fingerprint" per OpenRefine)
- Erzeugen einer csv-Datei mit allen Original-Datenzeilen und der Zuordnung der Normalformen zu den Original-Bezeichnungen 
- Erzeugen einer csv-Datei mit einem Eintrag für jede Normalform mit folgendem Aufbau:
  - graph_id -> Stringinhalt "" in jeder Zeile (die IDs werden per Skript generiert)
  - bezeichnung => Normalform
  - quelle => Quelle für Bezeichnung
  - datum => Datum der Festlegung der Normalform
  (**Aufbau noch dokumentieren**)

#### **2. Befüllen des Graphen 1/2**
- Import der csv-Datei mit den Normalformen in den Graph
- output: csv-Datei mit der Ausgangsbezeichnung + Zusatz "nodes"; diese Datei enthält in der Spalte "graph_id" die UIDs für die Normalformen

#### **3. Vorarbeiten mit externen Tools 2/2**
- Anreichern der aufbereiteten Original-Datensätze durch Zuweisen der "graph_norm_id" aus der Datei mit den Normalformen
- Erzeugen von csv-Dateien (**Aufbau noch dokumentieren**)

#### **4. Befüllen des Graphen 2/2**
- Import der csv-Dateien mit den Originalformen in den Graph
- output: csv-Dateien nach "Typ" mit der Ausgangsbezeichnung + Zusatz "nodes" => diese Dateien enthalten in der Spalte "graph_id" die UIDs für die Originalformen

**Wichtig:**
Die per Skript vergebenen UIDs gelten nur für den erzeugten Graph und sind nicht permanent. 

**Übersicht über den generellen Aufbau:**
https://excalidraw.com/#json=pxlMgIOL1cSSNMFVJTRrR,Y4W1E653b5XZEdF1D4kvlQ
**noch an aktuellen Stand anpassen**