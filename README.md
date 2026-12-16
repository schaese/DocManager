# 📁 KI-Dokumentenarchiv (DocManager)

**Vom Brief zur erledigten Aufgabe – 100 % serverlos im eigenen Google-Konto.**

Das **KI-Dokumentenarchiv** ist eine schlanke Progressive Web App (PWA), mit der Papierbriefe, Rechnungen, Verträge und PDFs direkt über das Smartphone oder den Desktop erfasst, per Vision-KI analysiert und strukturiert im eigenen Google Drive abgelegt werden. Zahlungsziele und Fristen werden automatisch erkannt und direkt als Aufgabe sowie als Termin im Google Kalender eingetragen.

---

## ✨ Kernfunktionen

* **📷 Schnelle Erfassung (Mobil & Desktop):** Mehrseitige Briefe direkt mit der Smartphone-Kamera fotografieren (inkl. Drehen, S/W-Kontrastfilter und automatischer Optimierung auf max. 2.000 px) oder PDFs per Drag-and-Drop hochladen.
* **🤖 Strukturierte KI-Extraktion (Gemini Vision):** Automatische Erkennung von Absender, Dokumenttyp, Kategorie, Datum, Rechnungsbetrag, Fälligkeit, IBAN, Verwendungszweck, Zusammenfassung (TL;DR) und komplettem Volltext.
* **🛡️ Validierung & Zahlungssicherheit:** Integrierte Mod-97-Prüfsummenvalidierung für IBANs sowie Plausibilitätsprüfung für Beträge und Fälligkeiten auf einer übersichtlichen Bestätigungskarte vor dem Speichern.
* **☁️ Drive-native Sidecar-Architektur:** Automatische Ordnerstruktur (`/DokumentenArchiv/{Jahr}/{Kategorie}/`) mit sprechenden Dateinamen (`YYYY-MM-DD_Absender_Typ_BetragEUR.pdf`). Alle Metadaten und Volltexte liegen offen und konfliktfrei als `.meta.json` direkt neben dem PDF.
* **⏰ Fristen- & Kalender-Synchronisation:** Offene Rechnungen und Fristen werden nach Dringlichkeit sortiert und automatisch mit Erinnerungen sowie Direktlink zum Originaldokument in den Google Kalender eingetragen.
* **🔍 Schnelle Suche & Mehrgeräte-Sync:** Lokaler `IndexedDB`-Suchindex für verzögerungsfreie Volltextsuche über alle Dokumente – jederzeit auf neuen Geräten direkt aus Google Drive wiederherstellbar.

---

## 🏗️ Architektur & Datenschutz

Die Anwendung folgt dem Prinzip **Drive-nativ & serverlos** (eine visuelle Übersicht liegt in [`architektur.html`](./architektur.html)):

* **Keine laufenden Kosten (0 €):** Rein statische Web-App (HTML5, CSS3, ES-Module) ohne eigenes Backend und ohne externe Datenbank – gehostet über GitHub Pages.
* **Volle Datenhoheit:** Alle Dokumente und Metadaten verbleiben ausschließlich im Google-Konto des Nutzers. Der Browser kommuniziert direkt über HTTPS mit der Google Drive API, Google Calendar API und Gemini API.
* **Minimale Berechtigungen:** Nutzt den Scope `drive.file` (Zugriff nur auf von der App selbst erstellte Dateien), `drive.appdata` (Einstellungen) und `calendar.events` (Fristen).

---

## 🚀 Schnellstart & Einrichtung

### 1. App öffnen oder lokal starten
* **Live (GitHub Pages):** `https://schaese.github.io/DocManager/`
* **Lokal am PC:**
  ```bash
  python -m http.server 8000
  ```
  Anschließend `http://localhost:8000` im Browser öffnen.

### 2. Zugangsdaten in der App hinterlegen (Tab „⚙️ Einstellungen“)
1. **Gemini API-Schlüssel:** Kostenlosen Schlüssel im [Google AI Studio](https://aistudio.google.com/) erstellen, in den Einstellungen eintragen und das gewünschte Flash-Modell (z. B. `gemini-3.5-flash`) festlegen.
2. **Google OAuth Client-ID:**
   * In der [Google Cloud Console](https://console.cloud.google.com/) ein Projekt anlegen und die **Google Drive API** sowie **Google Calendar API** aktivieren.
   * Im *OAuth-Zustimmungsbildschirm* (Typ: *Extern*) die eigene Google-E-Mail-Adresse unter **Testnutzer** eintragen.
   * Eine **OAuth-Client-ID** (Typ: *Webanwendung*) erstellen und als *Autorisierten JavaScript-Ursprung* `https://schaese.github.io` (bzw. `http://localhost:8000`) hinterlegen.
   * Die Client-ID in den App-Einstellungen speichern und oben rechts auf **Mit Google anmelden** tippen.

### 3. Als App installieren (PWA)
* **Android (Chrome):** Menü (`⋮`) → *„App installieren“* bzw. *„Zum Startbildschirm hinzufügen“*.
* **iOS (Safari):** Teilen-Symbol → *„Zum Home-Bildschirm“*.

---

## 📂 Projektstruktur

```text
DocManager/
├── index.html          # Oberfläche (Archiv, Aufgaben, Scannen, Einstellungen)
├── styles.css          # Mobile-first Styling inkl. Hell-/Dunkelmodus
├── app.js              # Hauptsteuerung & UI-Logik
├── manifest.json       # PWA-Konfiguration & Android Share Target
├── sw.js               # Service Worker für Offline-Betrieb
├── architektur.html    # Interaktives Architektur-Schaubild
└── js/
    ├── auth.js         # Google Identity Services (OAuth 2.0)
    ├── drive.js        # Google Drive API v3 (Ordner, PDF, .meta.json, Sync)
    ├── calendar.js     # Google Calendar API v3 & Fallback-Links
    ├── gemini.js       # Gemini Vision API & strukturiertes JSON-Schema
    ├── pdf.js          # Bildoptimierung & PDF-Erzeugung im Browser (jsPDF)
    ├── db.js           # Lokaler IndexedDB-Index & Volltextsuche
    └── validation.js   # IBAN-Prüfung (Mod 97), SHA-256 & Dateinamen
```

---

## 🗺️ Ausblick (Geplante Erweiterungen)

* **Frag dein Archiv (KI-Chat):** Fragen in natürlicher Sprache über alle archivierten Volltexte inkl. Quellenlinks.
* **GiroCode-Generator (EPC-QR):** Automatischer QR-Code in der Detailansicht zum direkten Einscannen in Banking-Apps.
* **Steuer-Sammler & Jahres-Export:** Tag-basierter Export (ZIP + Übersicht) für die Steuererklärung.
