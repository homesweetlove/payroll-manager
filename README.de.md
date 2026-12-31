<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# Payroll Manager — Gehaltsverwaltung für Akademie-Assistenten · Gehaltsrechner

[![CI](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-localStorage-F59E0B)

**Payroll Manager** (Payroll Desk, 조교급여대장) ist eine browserbasierte Web-App für **Gehaltsverwaltung (payroll management)**. Sie importiert die Excel-Anwesenheitsdaten von Assistenten und Lehrkräften einer Akademie, berechnet Grundlohn, Wochenruhe-Zuschlag, Nacht- und Feiertagszuschläge sowie Abzüge und exportiert das Gehaltsbuch als Excel und Lohnabrechnungen als PDF. Die Berechnung stützt sich auf stundenweise Anwesenheit, sodass die App auch als Gehaltsrechner für stundenweise bezahlte Assistenten oder Aushilfen dienen kann.

Daten werden nicht an einen Server gesendet. Sie liegen nur im `localStorage` des verwendeten Browsers und werden per JSON-Datei gesichert und wiederhergestellt. Es handelt sich nicht um ein rechtlich zertifiziertes Lohn- oder Steuersystem.

## Funktionen

| Bereich | Funktion |
| --- | --- |
| Mitarbeiterverwaltung (조교 관리) | Name, Position, Stundenlohn, Standardplan für Werktage, Wochenruhetag, Zahltag, Bankkonto, Standardzulagen (직책·자격·업무추진·출납·식대·기타·누락금), Austrittsplan mit D-day und druckbare 사직서/계약종료합의서 |
| Anwesenheitsimport (근태 가져오기) | Liest `.xlsx`, `.xls` oder `.csv`; ordnet Zeilen registrierten Mitarbeitenden anhand des Namens zu; normalisiert Excel-Serienzeilen und koreanische Zeitangaben wie `오후 6시 30분` |
| Anwesenheitsprüfung (근태 확인) | Schaltet Pausen, Abwesenheit, bezahlten Urlaub, Feiertagsarbeit und Nachtarbeit je Datensatz um; Toleranz-Einrasten von Kommen/Gehen auf die Planzeit (Standard ±3 Min.); wochenweise Einstellung des Wochenruhe-Zuschlags (auto / zahlen / nicht zahlen) mit anteiligen Tagen |
| Gehaltsberechnung (급여 계산) | Grundlohn, Wochenruhe-Zuschlag (주휴수당, Wochenstunden ≥ 15), Nachtzuschlag (22:00–06:00, +0.5×), Feiertagsarbeitszuschlag (+0.5×), Urlaubsentgelt, aufgeschlüsselte Zulagen |
| Abzüge (공제) | 3.3% Quellensteuer für Freiberufler (소득세 3.0% + 지방소득세 0.3%), Schätzungen der vier Hauptversicherungen (국민연금·건강보험·장기요양·고용보험) oder ein eigener Satz |
| Lohnabrechnungen (임금명세서) | Abrechnung je Mitarbeiter, Download einer einzelnen PDF, alle Abrechnungen als PDFs in einem ZIP |
| Exporte | Formatiertes mehrblättriges `.xlsx`-Gehaltsbuch, Audit-`.csv`, Berichtspaket `.json`, Mitarbeiter- und Vollsicherungs-`.json` |
| Dashboard (대시보드) | Gespeicherte Gehaltshistorie, Bearbeitung eines gespeicherten Berichts, Audit-Ansicht nach Zeitraum und Akademie, Personalkostenübersicht, Sicherungserinnerung |

Der Überstundenzuschlag (연장근로수당) wird **nicht** berechnet: der Überstundenzweig in `PayrollCreation.tsx` ist deaktiviert, und der gespeicherte Betrag bleibt 0.

Voreingestellte Abzugssätze sind Konstanten in `src/constants.ts`. Sie sind keine Garantie für die Einhaltung aktueller Steuer- oder Versicherungsregeln.

## Funktionsweise

```mermaid
flowchart LR
    A[조교 관리<br/>Employee settings] --> B[근태 파일 업로드<br/>.xlsx / .xls / .csv]
    B --> C[근태 확인<br/>Breaks, leave, holiday, night, grace period]
    C --> D[주휴수당 확인<br/>Per-week pay / pro-rata]
    D --> E[급여 계산<br/>Base + allowances − deductions]
    E --> F[급여대장 .xlsx]
    E --> G[임금명세서 PDF / ZIP]
    E --> H[결과 패키지 .json]
    A -. saved to .-> S[(Browser localStorage)]
    H -. saved to .-> S
    S --> I[대시보드<br/>History, audit, full backup]
```

## Schnellstart

Erfordert Node.js und npm, die mit Vite 6 kompatibel sind (Node.js 20+ empfohlen; CI verwendet Node.js 22).

```bash
git clone https://github.com/homesweetlove/payroll-manager.git
cd payroll-manager
npm install
npm run dev
```

Öffnen Sie `http://localhost:3000`.

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build
npm run preview  # Preview the production build
npm run clean    # Remove dist/
```

Es wird kein API-Schlüssel und keine Datenbank benötigt. Siehe [`.env.example`](./.env.example).

### Typischer Ablauf

1. Unter **조교 관리** jeden Mitarbeitenden mit Stundenlohn, Standardplan und Abzugsart registrieren.
2. Unter **급여 정산** den Akademienamen eingeben und die Anwesenheitstabelle hochladen.
3. Anwesenheit prüfen und Pausen, bezahlten Urlaub, Feiertags-/Nachtarbeit, die Toleranzzeit und den Wochenruhe-Zuschlag anpassen.
4. Brutto, Abzüge und Netto jedes Mitarbeitenden prüfen; bei Bedarf die Abzugsart je Person überschreiben.
5. Das `.xlsx`-Gehaltsbuch, Lohnabrechnungs-PDFs oder das Berichts-`.json`-Paket exportieren.
6. Im Dashboard frühere Berichte prüfen und regelmäßig eine **vollständige JSON-Sicherung** herunterladen.

### Spalten der Anwesenheitsdatei

Der Importer liest das **erste Arbeitsblatt** und überspringt die Kopfzeile.

| Spalte | Feld |
| --- | --- |
| A | Anwesenheitsdatum (Excel-Seriendatum oder Datumszeichenfolge) |
| B | Mitarbeitername, muss genau einem registrierten Mitarbeitenden entsprechen |
| E | Kommen-Zeit |
| F | Gehen-Zeit |

Andere Spalten werden ignoriert. Zeilen ohne Datum oder Namen oder mit einem nicht registrierten Namen werden übersprungen. Eine Zeile ohne Kommen/Gehen oder mit `-` wird als abwesend markiert.

### Exportierte Dateien

- **Excel-Arbeitsmappe (`.xlsx`)**: `대시보드`, `급여대장`, `직원별 상세명세`, `근태기록`, plus `전월대비 비교`, wenn ein Vergleich mit dem Vorzeitraum vorliegt.
- **PDF / ZIP**: eine Lohnabrechnung oder alle Mitarbeiterabrechnungen in einem ZIP.
- **Audit-CSV (`.csv`)**: `급여정산감사대장`, heruntergeladen aus der Audit-Ansicht des Dashboards.
- **JSON (`.json`)**: Mitarbeitersicherung (alle oder ausgewählte), Vollsicherung (Mitarbeitende + Berichte) und Gehaltsberichtspaket mit Einstellungen und Anwesenheit.

## Datenverarbeitung

Mitarbeiterdatensätze können Resident-Registration-Nummern (주민등록번호), Bankkonten, Gehälter und Anwesenheit enthalten.

- Die Speicherung erfolgt im Browser-`localStorage` und ist **nicht verschlüsselt**. Jede Person mit Zugriff auf dasselbe Browserprofil kann sie lesen.
- Exportierte JSON-, Excel- und PDF-Dateien können personenbezogene Daten enthalten. Echte Mitarbeiterdateien nicht committen.
- Das Löschen von Browserdaten oder ein Gerätewechsel entfernt gespeicherte Datensätze. Sicherungen aufbewahren und Wiederherstellungen mit Beispieldaten testen.
- Es gibt kein Login, keine Zugriffskontrolle und keine serverseitige Synchronisierung.
- Vor der Auszahlung echter Löhne Anspruch, Rundung, Steuer- und Versicherungsregeln anhand jeder Abrechnung selbst prüfen.

Für Demos nur fiktive Mitarbeitende und erfundene Anwesenheit verwenden.

## Tech-Stack

| Schicht | Werkzeuge |
| --- | --- |
| UI | React 19, lucide-react, Motion |
| Sprache / Build | TypeScript 5.8, Vite 6 |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Tabellen | `xlsx-js-style` (Anwesenheitsimport, formatierter Arbeitsmappen-Export) |
| PDF / ZIP | `jspdf`, `html2canvas-pro`, `jszip` |
| Daten | `date-fns` |
| Speicher | Browser-`localStorage` mit schema-versioniertem, validiertem JSON |
| CI / Hosting | GitHub Actions (`Verify`: Typprüfung + Build), Vercel-SPA-Rewrites |

## Repository-Struktur

```text
.
├── .github/workflows/ci.yml   # TypeScript check and production build
├── index.html                 # App shell (Payroll Desk — 조교 급여관리)
├── src/
│   ├── App.tsx                # Navigation, persistence, dashboard header
│   ├── views/
│   │   ├── Main.tsx           # Dashboard, history, audit, backups
│   │   ├── EmployeeManagement.tsx
│   │   └── PayrollCreation.tsx # Import, review, calculation, export
│   ├── components/
│   │   └── WageStatementSheet.tsx
│   ├── lib/
│   │   ├── storage.ts         # localStorage read/write with validation
│   │   ├── dataValidation.ts  # JSON backup validation
│   │   ├── excelExport.ts     # Styled .xlsx workbook
│   │   ├── pdfExport.ts       # PDF and ZIP export
│   │   └── utils.ts           # Weekly holiday pay, night hours, time parsing
│   ├── constants.ts           # Deduction rate presets
│   └── types.ts               # Employee, attendance, report types
├── vercel.json
└── README.ko.md               # 한국어 문서
```

## Umfang

Ein Local-first-Prototyp zur Organisation der Akademiegehaltsabrechnung. Er ist kein produktiver HR-/Payroll-Dienst, kein zertifizierter Lohnrechtsrechner und keine Anbindung an die Steuerbehörde.
