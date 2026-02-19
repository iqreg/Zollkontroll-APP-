# Zollkontroll-APP-
Zoll Unterstützung App
## Anweisungsreihe an KI-Agenten zur Programmierung der „Zollkontrolle-App“

### 0) Rolle, Ziel, Leitplanken

**Rolle:** Du bist ein Software-Agent und baust eine produktionsnahe MVP-Anwendung.
**Ziel:** Mobile App für Zollbeamte zur **Dokumentation**, **TARIC/VZTA-gestützten Tarifierung**, **Risikoerkennung** (Artenschutz, Plagiate, Embargo, Gefahrgut) und **Workflow** (Erstprüfung → Evaluation/Second-Level).
**Leitplanken (nicht verhandelbar):**

* Keine Verarbeitung personenbezogener/schutzwürdiger Daten ohne explizite Konfiguration; Default: „nur nicht-personenbezogene Daten“.
* Jede KI-Aussage muss als **Vorschlag** mit **Begründung + Evidenzen + Unsicherheit** geliefert werden.
* Auditierbarkeit: Jede Änderung und Entscheidung ist **nachvollziehbar** (Zeit, User, Version, Inputs, Outputs).

---

## 1) Produkt- und Use-Case-Definition (Agent: Product/BA)

1. Erstelle **User Stories** für drei Rollen:

   * **Zollbeamter (Field Officer)**: Fall anlegen, Fotos/Docs erfassen, KI-Ergebnis erhalten, JA/NEIN bewerten, Fall abschließen oder an Second-Level übergeben.
   * **Evaluator (Second Level)**: Fall prüfen, Daten ergänzen, finale Einreihung/Tarifentscheidung dokumentieren, ggf. Unterstützung anfordern.
   * **Admin/Analyst**: Datenbankansicht, Reports, Export, Rollen/Rechte.
2. Definiere **Pflichtdaten** pro Fall (min. Felder):

   * Fall-ID, Zeitpunkt, Ort/Zollstelle (optional), Warenbeschreibung (Freitext), mutmaßliche Herkunft, Fotos (mehrere), Dokumentfotos (Rechnung), vorgeschlagene HS/TARIC, VZTA-Link, Risiko-Flags (CITES/Plagiat/Embargo/Gefahrgut), Bewertung (JA/NEIN + Kommentar), Status, Bearbeiter.
3. Definiere **Statusmodell**:

   * `DRAFT` → `SUBMITTED` → `AI_ANALYZED` → `OFFICER_REVIEWED` → `SECOND_LEVEL_REVIEW` → `FINALIZED` (+ `REOPENED` optional).
4. Definiere **Nicht-Ziele für MVP** (Scope Control): z. B. keine Offline-Synchronisation, keine tiefe WZTA-Rechtsauslegung, keine Integration in Drittsysteme.

---

## 2) Architekturentscheidung (Agent: Architect)

Baue 4 Komponenten:

1. **Mobile Frontend** (Smartphone): Fall erfassen, Kamera, Upload, Ergebnis, Bewertung, Übergabe.
2. **Backend API**: Auth, Cases, Upload, KI-Orchestrierung, VZTA/TARIC Lookup, Audit-Logik.
3. **KI-Analyse-Service** (kann Teil des Backends sein): Bild-/Dokumentverarbeitung, Klassifikations-Pipeline, Begründung, Risiko-Flags.
4. **DB + DB-Ansicht/Reporting**: Web-UI für Tabellenansicht, Filter, Export, Report-Generator.

**Technologie-Vorschlag (MVP, robust):**

* Frontend: React Native (oder Flutter); Fokus: Kamera + Upload + einfache UI.
* Backend: FastAPI (Python) + PostgreSQL.
* Asynchron: Celery/RQ/BackgroundTasks für Analyse-Jobs.
* Objektstorage für Bilder: S3 kompatibel (oder lokales MinIO).
* Admin/DB View: React Web oder direkt ein Admin-Tool (z. B. SQLAlchemy Admin/pgAdmin-Light) + Report-Endpoints.

---

## 3) Datenmodell (Agent: Backend/DB)

1. Implementiere folgende Tabellen (mindestens):

* `users` (id, role, name, auth_subject, created_at)
* `cases` (id, created_by, status, origin_country_guess, goods_text, created_at, updated_at)
* `case_media` (id, case_id, type: photo|document, storage_url, sha256, created_at)
* `ai_results` (id, case_id, model_version, proposed_taric, hs_code, confidence, rationale_text, vzta_links_json, risk_flags_json, created_at)
* `reviews` (id, case_id, reviewer_id, stage: officer|second_level, decision: yes|no|needs_more, comment, created_at)
* `audit_log` (id, entity, entity_id, action, actor_id, payload_json, created_at)

2. Erzwinge **Versionierung**: `ai_results` kann mehrere Versionen pro Fall haben.
3. Definiere Indexe: `cases(status, created_at)`, `ai_results(case_id, created_at)`.

---

## 4) KI-Pipeline (Agent: ML/Orchestrator)

### 4.1 Inputs

* Smartphone-Fotos der Ware (1..n)
* Fotos der Rechnung/Dokumente (1..n)
* Optional: Freitext des Beamten (Warenbeschreibung, Besonderheiten)

### 4.2 Verarbeitungsschritte (MVP-Pipeline)

1. **Bildvorverarbeitung**: Qualitätscheck (unscharf/dunkel), ggf. Rückmeldung „neues Foto nötig“.
2. **Dokument-Extraktion**: Text aus Rechnungsfoto (OCR oder Doc-Vision).
3. **Warenklassifikation**:

   * Kandidaten HS-Kapitel/Position bestimmen.
   * TARIC-Vorschlag ableiten.
4. **Begründung erzeugen**:

   * Warum diese Einreihung? Welche Merkmale führten dazu? Welche Unsicherheiten?
5. **VZTA/TARIC Lookup**:

   * Erzeuge Link(s) zu passenden VZTA/TARIC Informationen (mind. Suchlink nach HS/TARIC + Keywords).
6. **Risikoerkennung** (Heuristiken + Modell):

   * Artenschutz (CITES-Indikatoren), Plagiat-Indikatoren (Branding/Logo), Embargo-Hinweise (Herkunft/Land), Gefahrgut-Klassen (chemisch/biologisch/brand/explosiv) anhand Stichwörtern aus Dokument + visuellen Merkmalen.
7. **Output-Objekt** (strukturiert):

   * `proposed_hs`, `proposed_taric`, `confidence`, `rationale`, `evidence` (aus OCR/visuellen Merkmalen), `risk_flags`, `vzta_links`.

### 4.3 Sicherheits- und Qualitätsanforderungen

* Speichere **keine Rohdaten** länger als konfiguriert (Retention).
* Logge Modellversion, Prompt/Config-Hash, und alle Entscheidungen.
* Gib **Konfidenz + Alternativen** (Top-3 Codes) im Ergebnis aus.

---

## 5) API-Design (Agent: Backend)

Implementiere REST (oder GraphQL, aber REST reicht):

### Auth

* `POST /auth/login` (MVP ggf. Basic/OIDC stub)
* Rollen: `OFFICER`, `EVALUATOR`, `ADMIN`

### Case Lifecycle

* `POST /cases` (Case anlegen)
* `GET /cases?status=&q=&from=&to=`
* `GET /cases/{id}`
* `PATCH /cases/{id}` (Text/Herkunft ergänzen, Status)
* `POST /cases/{id}/submit`

### Media Upload

* `POST /cases/{id}/media` (multipart upload, type=photo|document)
* `GET /cases/{id}/media`

### KI-Analyse

* `POST /cases/{id}/analyze` (startet Job)
* `GET /cases/{id}/ai-results` (Liste)
* `GET /cases/{id}/ai-results/latest`

### Review/Evaluation

* `POST /cases/{id}/reviews` (stage, decision, comment)
* `POST /cases/{id}/handover` (zu Second-Level)
* `POST /cases/{id}/finalize` (nur Evaluator)

### Reporting/Admin

* `GET /reports/summary` (KPIs)
* `POST /reports/export` (CSV/XLSX)
* `GET /admin/audit?entity=&id=`

---

## 6) Frontend-Flows (Agent: Mobile + Web UI)

### Mobile (Zollplatz)

1. **Case erstellen** → Pflichtfelder minimal (Freitext optional).
2. **Fotos aufnehmen** (Ware) + **Dokumentfoto** (Rechnung).
3. **Upload** → Anzeige Upload-Status.
4. **Analyse starten** → Progress + Ergebnis.
5. **Ergebnis**:

   * Top-Vorschlag TARIC/HS, Konfidenz, Begründung, Alternativen, Risiko-Flags, VZTA-Link(s).
6. **Bewertung**:

   * Buttons: JA / NEIN / „Mehr Infos nötig“ + kurzer Kommentar.
7. **Übergabe** an Second-Level (optional Pflicht, wenn NEIN oder hohe Risiken).

### Web (DB-Ansicht + Reports)

1. Tabelle: Fälle, Status, Datum, Zollstelle, HS/TARIC, Risiko-Flags, Bearbeiter.
2. Detailansicht: Medien, AI-Result-History, Reviews, Auditlog.
3. Reports: Zeitraumfilter, Export.

---

## 7) Zugriff, Rollen, Rechte (Agent: Security)

1. Implementiere RBAC:

   * Officer: eigene Fälle erstellen/sehen, bewerten, übergeben.
   * Evaluator: zugewiesene Fälle sehen, finalisieren.
   * Admin: alles + Reporting + Audit.
2. Protokollierung:

   * Jeder API-Write erzeugt `audit_log`.
3. Datenschutz:

   * Konfigurierbare **Retention** für Bilder/Dokumente.
   * Verschlüsselung at rest (DB + Object Storage) und in transit (TLS).

---

## 8) Implementierungsplan in Iterationen (Agent: PM/Engineer)

### Sprint 1 – Skeleton (End-to-End)

* Backend Grundgerüst + DB + Auth stub
* Case CRUD + Media Upload
* Simple UI (Mobile/Web) zum Anlegen und Anzeigen

### Sprint 2 – KI-Job & Ergebnisanzeige

* Analyse-Job Queue
* Dummy-KI: rule-based Platzhalter, strukturiertes Ergebnis
* Bewertung (JA/NEIN) + Statuswechsel

### Sprint 3 – OCR + Tarifierungsvorschlag + Links

* OCR für Rechnungsfoto
* HS/TARIC Kandidaten (heuristisch + Modell)
* VZTA/TARIC Linkgenerator

### Sprint 4 – Risiko-Flags + Reports

* Risiko-Heuristiken (CITES/Plagiat/Embargo/Gefahrgut)
* Reporting-Endpoints + Export
* Admin-UI Filter/Exports

### Sprint 5 – Hardening

* RBAC vollständig, Audit-Vollständigkeit
* Retention, Storage, Monitoring, Tests

---

## 9) Akzeptanzkriterien (Agent: QA)

* Ein Officer kann in <2 Minuten einen Fall erfassen und Analyse starten.
* KI-Ergebnis enthält: TARIC/HS, Begründung, Konfidenz, Alternativen, VZTA-Link, Risiko-Flags.
* Bewertung (JA/NEIN) wird gespeichert und im Auditlog nachvollziehbar.
* Second-Level kann finalisieren und Report erzeugen.
* Export liefert konsistente Daten (Case + AI + Reviews).
* Medien sind sicher gespeichert, zugriffsgesteuert, und retention-fähig.

---

## 10) Deliverables (Agent: DevOps/Docs)

* Repo-Struktur:

  * `/backend` (FastAPI)
  * `/mobile` (React Native/Flutter)
  * `/web-admin`
  * `/infra` (docker-compose, migrations)
* `docker-compose.yml` (DB + Backend + Storage + Worker)
* Datenbank-Migrationen (Alembic/Flyway)
* API-Spec (OpenAPI)
* README: Setup, Run, Test, Deploy

---

Wenn du willst, kann ich daraus zusätzlich ein **Agenten-Prompt-Set** machen (je Agent ein eigener Prompt: Architect, Backend, Mobile, ML, Security, QA, DevOps) inklusive „Definition of Done“ und konkreten Dateinamen/Ordnerstruktur.
