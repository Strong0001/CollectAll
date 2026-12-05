# CollectAll

**Verteiltes KI-System zur Edge-basierten Bildsegmentierung und automatisierten Erkennung und Marktwertschätzung von Gegenständen per Kamera-Scan.**


## App Demo
https://github.com/user-attachments/assets/91729379-4464-4555-9b41-2fad0eb0a9d6
> Im Video sind für diesen User-Account ausschließlich die Kategorien *Lego Sets* und *Videospiele* aktiv.

---

## Einleitung

CollectAll ist eine Full-Stack-Anwendung zur kamerabasierten Erfassung und Bewertung von Gegenständen. Eine On-Device-ML-Pipeline segmentiert mehrere Gegenstände innerhalb eines Bildes und ermöglicht deren gezielte Auswahl.

Die anschließende KI-Analyse erfolgt über einen vierstufigen, parallelisierten LLM-Workflow. Dieser erkennt einzelne Objekte, ordnet sie den passenden Kategorien zu, prüft mögliche Zusammengehörigkeiten und extrahiert kategoriespezifische Merkmale als strukturierte JSON-Daten.

Anschließend werden die erkannten Gegenstände durch trainierte ML-Modelle bewertet. Bei unzureichender Datenlage dient eine LLM-basierte Schätzung als Fallback. Änderungen wertrelevanter Merkmale führen zu einer aktualisierten Schätzung.

Nutzer können eigene Verkäufe melden. Eine separate Validierungspipeline prüft die Plausibilität der gemeldeten Verkaufspreise und stellt freigegebene Datensätze für das automatisierte ML-Training bereit.


> **Projekt-Status:** Der Quellcode dieses Projekts ist aktuell privat. Dieses Repository dient als Architektur-Dokumentation und Portfolio-Showcase für Systemdesign, KI-Integration und CI/CD-Pipelines.


### Tech Stack

**KI & Machine Learning**  
![Meta SAM 2](https://img.shields.io/badge/Meta%20SAM2-0668E1?style=flat&logo=meta&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX-000000?style=flat&logo=onnx&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=google-gemini&logoColor=white)
![Azure Machine Learning](https://img.shields.io/badge/Azure%20Machine%20Learning-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Azure AutoML](https://img.shields.io/badge/Azure%20AutoML-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1D2B44?style=flat)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)

**Backend**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-05998B?style=flat&logo=fastapi&logoColor=white)
![Azure PostgreSQL](https://img.shields.io/badge/Azure%20PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

**Cloud & Infrastruktur**  
![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0089D6?style=flat&logo=microsoft-azure&logoColor=white)
![Azure Container Apps](https://img.shields.io/badge/Container%20Apps-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![Azure Container Apps Jobs](https://img.shields.io/badge/Container%20Apps%20Jobs-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![Azure Queue Storage](https://img.shields.io/badge/Azure%20Queue-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![Azure Blob Storage](https://img.shields.io/badge/Blob%20Storage-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

**DevOps & CI/CD**  
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Frontend**  
![.NET MAUI](https://img.shields.io/badge/.NET%20MAUI-512BD4?style=flat&logo=.net&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat&logo=sqlite&logoColor=white)

---

## Systemarchitektur & Datenfluss

Das System basiert auf einer strikten Trennung zwischen mobilem Client, Backend-Services und asynchronen Workern, um Skalierbarkeit und Ausfallsicherheit zu gewährleisten.

<p align="center">
  <img src="assets/architecture-diagramm.jpg"><br>
  <sub>High-Level Architektur: Client, Cloud Compute, Data Layer & Pipelines</sub>
</p>


### Architektur & Design-Entscheidungen

Bei der Entwicklung lagen die Schwerpunkte auf Kosten, Latenz, Skalierbarkeit und Ausfallsicherheit.


* **Edge-Compute & asynchrone Parallelisierung (SAM 2 via ONNX):**<br>
Die Generierung der Bild-Embeddings für die Segmentierung erfolgt direkt auf dem Endgerät des Nutzers. Die lokale Inferenz läuft parallel zur KI-Analyse im Backend.<br>
**Problem & Lösung:**<br>
Die Bildsegmentierung ist rechenintensiv und würde bei einer serverseitigen Ausführung zusätzliche Compute-Ressourcen benötigen. Durch die Auslagerung auf das Endgerät entfallen diese Kosten im Backend. Gleichzeitig verkürzt die parallele Verarbeitung die Wartezeit beim Scan.


* **Multimodale Objektanalyse & LLM-Orchestrierung:**<br>
Ein vierstufiger LLM-Workflow erkennt mehrere Objekte innerhalb eines Bildes, ordnet sie Kategorien zu, prüft mögliche Zusammengehörigkeiten und extrahiert kategoriespezifische Merkmale als strukturierte JSON-Daten.<br>
**Problem & Lösung:**<br>
Bei einer einzelnen LLM-Anfrage können Gegenstände übersehen, falsch zugeordnet oder mehrfach erkannt werden. Die Analyse wurde deshalb in mehrere spezialisierte Schritte aufgeteilt. Unabhängige Aufgaben werden parallel ausgeführt, um die zusätzliche Latenz gering zu halten.


* **LLM-Skalierung & Semantic Matching:**<br>
Die KI-Analyse erfolgt unabhängig von der Größe des bestehenden Gegenstandsdatenbestands. Erkannte Gegenstände werden mithilfe von Embeddings und Redis Vector Search bestehenden Datenbankeinträgen zugeordnet.<br>
**Problem & Lösung:**<br>
Mit wachsendem Datenbestand würde die Übergabe sämtlicher bekannter Gegenstände an das LLM den Tokenverbrauch und die Latenz erhöhen. Stattdessen erzeugt das LLM eine freie Gegenstandsbezeichnung, die anschließend über eine semantische Suche einem bekannten Datenbankeintrag zugeordnet wird.


* **AI Price Insights: Structured RAG & Tool Calling:**<br>
Ein KI-Assistent beantwortet Fragen zur Bewertung eines aktuell betrachteten Gegenstands. Über Backend-Tools kann das LLM auf dessen Merkmale, Bewertungen und verfügbare Verkaufsdaten zugreifen.<br>
**Problem & Lösung:**<br>
Das LLM kennt die aktuellen Daten der Anwendung nicht. Statt sämtliche Informationen bei jeder Anfrage mitzugeben, kann es die für die jeweilige Frage benötigten Daten gezielt über Tools abrufen.


* **Distributed Caching & Concurrency Control (Redis):**<br>
Systemdaten werden in über 10 logisch getrennten Cache-Bereichen in Redis vorgehalten und stehen mehreren Backend-Replikaten zur Verfügung.<br>
**Problem & Lösung:**<br>
Wenn mehrere Nutzer gleichzeitig denselben unbekannten Gegenstand scannen, können Race Conditions und doppelte Datenbankeinträge entstehen. Das System nutzt deshalb einen Cache-First Lookup mit transaktionalem Re-Check. Die Embedding-Generierung und der erste Lookup erfolgen ohne Lock gegen Redis. Bei einem Cache Miss wird innerhalb einer PostgreSQL-Transaktion mit Pessimistic Locking erneut geprüft, ob der Gegenstand bereits existiert, bevor ein neuer Eintrag erstellt wird.


* **LLM-gestützte Validierung von Verkaufsmeldungen:**<br>
Gemeldete Verkäufe werden durch einen asynchronen Worker auf Plausibilität geprüft. Das LLM berücksichtigt dabei sein eigenes Wissen, den User Score und vergleichbare Verkaufsmeldungen anderer Nutzer. Freigegebene Verkaufsmeldungen stehen anschließend für das ML-Training zur Verfügung. Die Ergebnisse der Validierung fließen auch in die Aktualisierung des User Scores ein.<br>
**Problem & Lösung:**<br>
Da Nutzer auch falsche oder unrealistische Verkaufspreise melden können, werden die Angaben nicht direkt für das Modelltraining verwendet. Die Validierung läuft unabhängig vom Scan-Prozess und vom eigentlichen Training.


* **Training Data Selection:**<br>
Die ML-Pipeline stellt für jede Kategorie einen Trainingsdatensatz aus den freigegebenen Verkaufsmeldungen zusammen. Bei der Auswahl werden das Verkaufsdatum, der User Score und die Verteilung der Meldungen auf verschiedene Nutzer berücksichtigt.<br>
**Problem & Lösung:**<br>
Nicht alle freigegebenen Daten sind gleichermaßen für das Training geeignet. Veraltete Verkaufspreise oder eine große Anzahl an Meldungen einzelner Nutzer können das Modell zu stark beeinflussen. Die Trainingsdaten werden deshalb vor jedem Training gezielt zusammengestellt.


* **Adaptive Modellwahl & automatisiertes Retraining (Azure ML AutoML):**<br>
Für jede Kategorie überwacht eine automatisierte ML-Pipeline die Entwicklung des Trainingsdatenbestands. Bei moderatem Datenzuwachs wird das bestehende Modell mit seiner aktuellen Konfiguration neu trainiert. Bei größerem Datenzuwachs wird Azure ML AutoML ausgeführt, um verschiedene Regressionsalgorithmen und Hyperparameter zu vergleichen. Das ausgewählte Modell wird über eine gemeinsame Preprocessing- und Deployment-Pipeline trainiert, versioniert und für die Preisprognose bereitgestellt.<br>
**Problem & Lösung:**<br>
Ein einmal ausgewählter Algorithmus muss bei wachsendem Datenbestand nicht weiterhin die beste Wahl sein. Gleichzeitig wäre ein vollständiger AutoML-Lauf bei jeder kleinen Datenänderung zu teuer. Deshalb werden reguläres Retraining und die erneute Modellselektion getrennt ausgeführt.


* **Dynamic Data Modeling & Server-Driven Architecture:**<br>
Neue Gegenstandskategorien und deren Merkmale können zur Laufzeit über ein Admin-Panel erstellt und verändert werden. Datenstrukturen, Analysekonfigurationen und Client-Darstellungen werden aus zentralen Kategoriedefinitionen abgeleitet.<br>
**Problem & Lösung:**<br>
Neue Kategorien sollen ohne erneuten App-Release bereitgestellt werden können. UI-Konfigurationen, zulässige Merkmalswerte und Analyseparameter werden deshalb vom Backend an den Client übertragen. Bei Änderungen werden die betroffenen Cache-Einträge invalidiert.


* **Observability & Evaluation:**<br>
Die Verarbeitung einzelner Scans und Verkaufsmeldungen sowie die Ausführung der ML-Pipeline können über die Admin-Ansicht nachvollzogen werden. OpenTelemetry und Azure Monitor werden für Tracing und Monitoring eingesetzt. Zusätzlich stehen separate Evaluationen für die Scan-Analyse und die Validierung von Verkaufsmeldungen zur Verfügung.<br>
**Problem & Lösung:**<br>
Bei parallelen und asynchronen Verarbeitungsschritten reichen einzelne Log-Einträge für die Fehlersuche häufig nicht aus. Durch das Tracing lassen sich die einzelnen Schritte, ihre Laufzeiten und aufgetretene Fehler nachvollziehen. Die Evaluationen dienen dazu, die Qualität der LLM-Ergebnisse zu überprüfen.

### Performance & Kosten

Die erkannten Gegenstände werden nach durchschnittlich **2,5 Sekunden**
als interaktive Segmentierungsmasken dargestellt, während die weitere
KI-Analyse im Hintergrund läuft.

Die folgenden Orientierungswerte basieren auf internen Testmessungen
mit Gemini 3.5 Flash-Lite.

| Scan-Szenario | Scan-Dauer (ca.) | Input-Tokens | Output-Tokens | LLM-Kosten (USD) |
|---|---:|---:|---:|---:|
| Standard-Scan | 4,8 s | 2.050 + 2.470 je Artikel | 430 + 290 je Artikel | 0,0017 + 0,0015 je Artikel |
| Mit Gruppierungsprüfung | 6,7 s | +2.920 je Gruppe | +85 je Gruppe | +0,0011 je Gruppe |
| Mit Gruppierungsprüfung und Recherche | 12,3 s | +12.770 je Gruppe | +1.180 je Gruppe | +0,0068 je Gruppe |

Die angegebenen Laufzeiten beziehen sich auf die KI-Analyse eines
gesamten Bildes mit mehreren Gegenständen, nicht auf einzelne Artikel.
Artikelanalysen und Gruppierungsprüfungen werden parallel ausgeführt,
sodass die Scan-Dauer nicht linear mit der Anzahl der Gegenstände steigt.

Die zusätzlichen Tokenwerte und Kosten beziehen sich jeweils auf den
Standard-Scan. Gruppierungsprüfungen und Recherchen erfolgen nur bei Bedarf.

Die Scan-Dauer wurde anhand der durchschnittlichen Laufzeiten der
einzelnen KI-Verarbeitungsschritte berechnet. Die Kosten berücksichtigen
ausschließlich den Tokenverbrauch auf Basis der API-Preise von
Gemini 3.5 Flash-Lite (Stand Dezember 2026).

### DevOps & CI/CD Pipeline

Die Deployment-Pipeline wird durch einen Merge in den main-Branch ausgelöst und besteht aus drei Phasen:

* **Phase 1: Unit Tests & Image Build (Sandbox):** Der Code wird zunächst in einer isolierten Build-Stage getestet. pytest-socket blockiert Netzwerkzugriffe während der Tests, externe Services werden gemockt und Datenbanktests laufen gegen SQLite In-Memory. Nach erfolgreichem Abschluss der Tests wird das Docker-Image gebaut.

* **Phase 2: Automated Integration Testing (Azure Container Apps Jobs):** Ein Azure Container Apps Job testet das erzeugte Image gegen eine separate Testumgebung. Dabei werden unter anderem Datenbank-Migrationen und die Kommunikation zwischen den Services geprüft.

* **Phase 3: Production Deployment (Revision Gating):** Erst nach erfolgreichem Integrationstest wird das Image als neue Azure Container App Revision ausgerollt.
---

## Hauptfunktionen & UX


### 1. Kamera-Scan & interaktive Multi-Object-Erkennung

<p align="center">
  <img src="assets/scan-example.PNG" width="250"><br>
  <sub>On-Device-Segmentierung via SAM 2</sub>
</p>

Die App segmentiert mehrere Gegenstände innerhalb eines Bildes und legt interaktive Masken über die erkannten Objekte. Nutzer können einzelne Gegenstände auswählen und erhalten die erkannten Merkmale sowie eine erste Marktwertschätzung.


### 2. Sammlungsverwaltung & merkmalsbasierte Neubewertung

<table align="center">
  <tr>
    <td align="center" style="border: none;">
      <img src="assets/category-page-stock.jpg" width="250"><br>
      <sub>Aktuelle Sammlung</sub>
    </td>
    <td align="center" style="border: none;">
      <img src="assets/category-page-sold.jpg" width="250"><br>
      <sub>Verkaufte Gegenstände</sub>
    </td>
  </tr>
</table>

Die Sammlung ist in Kategorien und Detailansichten einzelner Gegenstände unterteilt. Erkannte Merkmale können nachträglich angepasst werden. Bei Änderungen wertrelevanter Merkmale wird der Gegenstand erneut bewertet. Gegenstände im Bestand sowie verkaufte Gegenstände können getrennt angesehen werden.


### 3. Verkaufsmeldungen

<p align="center">
  <img src="assets/sale-report.jpg" width="250"><br>
  <sub>Verkaufsmeldung</sub>
</p>

Nutzer können gespeicherte Gegenstände als verkauft markieren und den tatsächlich erzielten Verkaufspreis angeben. Die Gegenstände werden anschließend im Bereich „Verkauft“ angezeigt.

Die gemeldeten Verkaufspreise werden im Hintergrund validiert. Freigegebene Meldungen können für zukünftige Modelltrainings verwendet werden.


### 4. Wertentwicklung & Datenvisualisierung

<p align="center">
  <img src="assets/Valuation.jpg" width="250"><br>
  <sub>Wertermittlung über 7 Tage</sub>
</p>

Nutzer können die historische Wertentwicklung ihrer gesamten Sammlung sowie einzelner Kategorien und Gegenstände einsehen.


### 5. Dynamische Kategorien-Auswahl

<p align="center">
  <img src="assets/Category_Change.jpg" width="250"><br>
  <sub>Kategorien-Übersicht</sub>
</p>

Nutzer können aus den serverseitig freigeschalteten Gegenstandskategorien auswählen, welche Bereiche in ihrer App aktiv sein sollen.


### 6. Mehrsprachigkeit (On-the-Fly)

Die Benutzeroberfläche und dynamische Inhalte können direkt in den Einstellungen zwischen Deutsch und Englisch umgeschaltet werden, ohne die App neu starten zu müssen.


### 7. User-Accounts & Data Security

<p align="center">
  <img src="assets/Register.jpg" width="250"><br>
  <sub>Nutzer-Registrierung</sub>
</p>

JWT-basierte Authentifizierung schützt den Zugriff auf benutzerspezifische Backend-Funktionen. Persönliche Sammlungsdaten werden lokal in SQLite auf dem Endgerät gespeichert.


### 8. Admin-Dashboard, Monitoring & Evaluation
<table align="center">
  <tr>
    <td align="center" style="border: none;">
      <img src="assets/admin-page.jpg" width="230"><br>
      <sub>Admin-Übersicht</sub>
    </td>
    <td align="center" style="border: none;">
      <img src="assets/scan-statistic.jpg" width="230"><br>
      <sub>Live Scan-Statistik</sub>
    </td>
    <td align="center" style="border: none;">
      <img src="assets/token-statistic.jpg" width="230"><br>
      <sub>API Kosten-Monitoring</sub>
    </td>
  </tr>
</table>

Über das Admin-Panel können Kategorien, Merkmale und UI-Konfigurationen zur Laufzeit verwaltet werden.

Zusätzlich stehen folgende Funktionen zur Verfügung:

* **Scan Statistics:** Scan-Dauer, Anzahl der Scans, Tokenverbrauch und API-Kosten.
* **Scan Tracking:** Nachverfolgung einzelner Scans und ihrer Verarbeitungsschritte.
* **Sale Report Tracing:** Nachverfolgung der Validierung einzelner Verkaufsmeldungen.
* **ML Pipeline Tracing:** Übersicht über die einzelnen Schritte der ML-Pipeline.
* **Azure Monitoring:** Überwachung der eingesetzten Azure-Dienste.
* **Scan Evaluation:** Evaluation der KI-basierten Objekterkennung und Merkmalsextraktion.
* **Sale Report Evaluation:** Evaluation der LLM-basierten Validierung von Verkaufsmeldungen.

