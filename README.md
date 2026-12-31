<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Payroll Manager — 학원 조교 급여 관리 · 급여 계산기

[![CI](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-localStorage-F59E0B)

**Payroll Manager**(Payroll Desk, 조교급여대장)는 학원 조교·강사의 출퇴근 엑셀을 불러와 기본급, 주휴수당, 야간·공휴일 가산수당과 공제를 계산하고, 급여대장 엑셀과 임금명세서 PDF로 내보내는 브라우저 기반 **급여 관리(payroll management)** 웹앱입니다. 시급제 조교나 알바 급여 계산기로도 쓸 수 있게 시간 단위 근태를 기준으로 계산합니다.

데이터는 서버로 전송되지 않고 사용 중인 브라우저의 `localStorage`에만 저장되며, JSON 파일로 백업·복원합니다. 법적 정확성이 인증된 급여·세무 시스템이 아닙니다.

## Features

| Area | What it does |
| --- | --- |
| Employee management (조교 관리) | Name, position, hourly wage, weekday standard schedule, weekly holiday, payday, bank account, default allowances (직책·자격·업무추진·출납·식대·기타·누락금), resignation schedule with D-day and printable 사직서/계약종료합의서 |
| Attendance import (근태 가져오기) | Reads `.xlsx`, `.xls` or `.csv`; matches rows to registered employees by name; normalizes Excel serial times and Korean time strings such as `오후 6시 30분` |
| Attendance review (근태 확인) | Toggle breaks, absence, paid leave, public-holiday work and night work per record; grace-period snapping of clock-in/out to the scheduled time (default ±3 min); per-week weekly-holiday-pay setting (auto / pay / no pay) with pro-rata days |
| Payroll calculation (급여 계산) | Base pay, weekly holiday allowance (주휴수당, weekly hours ≥ 15), night premium (22:00–06:00, +0.5×), public-holiday work premium (+0.5×), paid-leave pay, itemized allowances |
| Deductions (공제) | 3.3% freelancer withholding (소득세 3.0% + 지방소득세 0.3%), four-major-insurance estimates (국민연금·건강보험·장기요양·고용보험), or a custom rate |
| Wage statements (임금명세서) | Per-employee statement, single PDF download, all statements as PDFs in one ZIP |
| Exports | Styled multi-sheet `.xlsx` payroll workbook, audit `.csv`, report package `.json`, employee and full-backup `.json` |
| Dashboard (대시보드) | Saved payroll history, edit a saved report, audit view by period and academy, labor-cost summary, backup reminder |

Overtime premium (연장근로수당) is **not** calculated: the overtime branch in `PayrollCreation.tsx` is disabled and the stored amount stays 0.

Preset deduction rates are constants in `src/constants.ts`. They are not a guarantee of compliance with current tax or insurance rules.

## How it works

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

## Quickstart

Requires Node.js and npm compatible with Vite 6 (Node.js 20+ recommended; CI uses Node.js 22).

```bash
git clone https://github.com/homesweetlove/payroll-manager.git
cd payroll-manager
npm install
npm run dev
```

Open `http://localhost:3000`.

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build
npm run preview  # Preview the production build
npm run clean    # Remove dist/
```

No API key or database is needed. See [`.env.example`](./.env.example).

### Typical workflow

1. In **조교 관리**, register each employee with hourly wage, standard schedule and deduction type.
2. In **급여 정산**, enter the academy name and upload the attendance spreadsheet.
3. Review attendance and adjust breaks, paid leave, holiday/night work, the grace period and weekly holiday pay.
4. Check each employee's gross pay, deductions and net pay; override the deduction type per employee if needed.
5. Export the `.xlsx` payroll workbook, wage-statement PDFs, or the report `.json` package.
6. On the dashboard, review past reports and download a **full JSON backup** regularly.

### Attendance file columns

The importer reads the **first worksheet** and skips the header row.

| Column | Field |
| --- | --- |
| A | Attendance date (Excel serial date or date string) |
| B | Employee name, must match a registered employee exactly |
| E | Clock-in time |
| F | Clock-out time |

Other columns are ignored. Rows with a missing date or name, or an unregistered name, are skipped. A row without clock-in/out, or with `-`, is marked absent.

### Exported files

- **Excel workbook (`.xlsx`)**: `대시보드`, `급여대장`, `직원별 상세명세`, `근태기록`, plus `전월대비 비교` when a previous-period comparison is supplied.
- **PDF / ZIP**: one wage statement, or all employee statements bundled in a ZIP.
- **Audit CSV (`.csv`)**: `급여정산감사대장` downloaded from the dashboard audit view.
- **JSON (`.json`)**: employee backup (all or selected), full backup (employees + reports), and payroll report package with settings and attendance.

## Data handling

Employee records can include resident registration numbers (주민등록번호), bank accounts, pay and attendance.

- Storage is browser `localStorage`, **not encrypted**. Anyone with access to the same browser profile can read it.
- Exported JSON, Excel and PDF files can contain personal data. Do not commit real employee files.
- Clearing browser data or switching devices removes saved records. Keep backups and test restores with sample data.
- There is no login, access control or server-side sync.
- Before paying real wages, check eligibility, rounding, tax and insurance rules against each statement yourself.

For demos, use fictional employees and fabricated attendance only.

## Tech Stack

| Layer | Tools |
| --- | --- |
| UI | React 19, lucide-react, Motion |
| Language / build | TypeScript 5.8, Vite 6 |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Spreadsheets | `xlsx-js-style` (attendance import, styled workbook export) |
| PDF / ZIP | `jspdf`, `html2canvas-pro`, `jszip` |
| Dates | `date-fns` |
| Storage | Browser `localStorage` with schema-versioned, validated JSON |
| CI / hosting | GitHub Actions (`Verify`: type check + build), Vercel SPA rewrites |

## Repository Structure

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

## Scope

A local-first prototype for organizing academy payroll. It is not a production HR/payroll service, a certified wage-law calculator, or a tax-authority integration.
