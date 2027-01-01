<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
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

## 주요 기능

| 영역 | 지원 내용 |
| --- | --- |
| 직원 관리 (조교 관리) | 이름, 직급, 시급, 평일 기본 근무표, 주휴일, 급여일, 계좌, 기본 수당 (직책·자격·업무추진·출납·식대·기타·누락금), 퇴직 일정과 D-day, 인쇄용 사직서/계약종료합의서 |
| 근태 가져오기 | `.xlsx`, `.xls`, `.csv`를 읽고, 행을 등록된 직원 이름과 연결하며, 엑셀 시리얼 시간과 `오후 6시 30분` 같은 한국어 시간 문자열을 정규화 |
| 근태 확인 | 기록별로 휴게, 결근, 유급휴가, 공휴일 근무, 야간 근무를 전환. 출퇴근 시각을 예정 시각에 맞추는 유예 시간 스냅(기본 ±3분). 주차별 주휴수당 설정(자동 / 지급 / 미지급)과 일할 일수 |
| 급여 계산 | 기본급, 주휴수당(주간 근로시간 ≥ 15), 야간 가산(22:00–06:00, +0.5×), 공휴일 근무 가산(+0.5×), 유급휴가 수당, 항목별 수당 |
| 공제 | 프리랜서 3.3% 원천징수(소득세 3.0% + 지방소득세 0.3%), 4대보험 추정액(국민연금·건강보험·장기요양·고용보험), 또는 사용자 지정 요율 |
| 임금명세서 | 직원별 명세서, 단일 PDF 다운로드, 전체 명세서를 하나의 ZIP에 담은 PDF |
| 내보내기 | 서식 있는 다중 시트 `.xlsx` 급여대장, 감사용 `.csv`, 리포트 패키지 `.json`, 직원 및 전체 백업 `.json` |
| 대시보드 | 저장된 급여 이력, 저장된 리포트 수정, 기간·학원별 감사 보기, 인건비 요약, 백업 알림 |

연장근로수당은 **계산하지 않습니다**. `PayrollCreation.tsx`의 연장근로 분기는 비활성화되어 있고, 저장된 금액은 0으로 유지됩니다.

기본 공제 요율은 `src/constants.ts`의 상수입니다. 현재 세무·보험 규정을 준수한다는 보장은 아닙니다.

## 동작 방식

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

## 빠른 시작

Vite 6과 호환되는 Node.js 및 npm이 필요합니다(Node.js 20+ 권장, CI는 Node.js 22 사용).

```bash
git clone https://github.com/homesweetlove/payroll-manager.git
cd payroll-manager
npm install
npm run dev
```

`http://localhost:3000`을 엽니다.

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build
npm run preview  # Preview the production build
npm run clean    # Remove dist/
```

API 키나 데이터베이스는 필요하지 않습니다. [`.env.example`](./.env.example)을 참고하세요.

### 일반적인 사용 순서

1. **조교 관리**에서 각 직원의 시급, 기본 근무표, 공제 방식을 등록합니다.
2. **급여 정산**에서 학원명을 입력하고 근태 스프레드시트를 업로드합니다.
3. 근태를 확인하고 휴게, 유급휴가, 공휴일·야간 근무, 유예 시간, 주휴수당을 조정합니다.
4. 직원별 총지급액, 공제, 실지급액을 확인하고, 필요하면 직원별로 공제 방식을 바꿉니다.
5. `.xlsx` 급여대장, 임금명세서 PDF, 또는 리포트 `.json` 패키지를 내보냅니다.
6. 대시보드에서 과거 리포트를 검토하고 **전체 JSON 백업**을 정기적으로 내려받습니다.

### 근태 파일 열

가져오기는 **첫 번째 워크시트**를 읽고 헤더 행을 건너뜁니다.

| 열 | 필드 |
| --- | --- |
| A | 근태 일자(엑셀 시리얼 날짜 또는 날짜 문자열) |
| B | 직원명. 등록된 직원과 정확히 일치해야 함 |
| E | 출근 시각 |
| F | 퇴근 시각 |

다른 열은 무시합니다. 날짜나 이름이 없거나 등록되지 않은 이름인 행은 건너뜁니다. 출퇴근이 없거나 `-`인 행은 결근으로 표시합니다.

### 내보내는 파일

- **Excel 통합 문서 (`.xlsx`)**: `대시보드`, `급여대장`, `직원별 상세명세`, `근태기록`, 이전 기간 비교가 있으면 `전월대비 비교`.
- **PDF / ZIP**: 임금명세서 1건, 또는 전체 직원 명세서를 ZIP으로 묶은 파일.
- **감사 CSV (`.csv`)**: 대시보드 감사 보기에서 내려받는 `급여정산감사대장`.
- **JSON (`.json`)**: 직원 백업(전체 또는 선택), 전체 백업(직원 + 리포트), 설정과 근태를 포함한 급여 리포트 패키지.

## 데이터 처리

직원 기록에는 주민등록번호, 계좌, 급여, 근태가 포함될 수 있습니다.

- 저장소는 브라우저 `localStorage`이며 **암호화되지 않습니다**. 같은 브라우저 프로필에 접근할 수 있는 사람은 누구나 읽을 수 있습니다.
- 내보낸 JSON, Excel, PDF 파일에 개인정보가 포함될 수 있습니다. 실제 직원 파일을 커밋하지 마세요.
- 브라우저 데이터를 지우거나 기기를 바꾸면 저장된 기록이 사라집니다. 백업을 보관하고 샘플 데이터로 복원을 시험하세요.
- 로그인, 접근 제어, 서버 측 동기화는 없습니다.
- 실제 임금을 지급하기 전에 각 명세서를 기준으로 지급 요건, 반올림, 세금, 보험 규칙을 직접 확인하세요.

데모에는 가상의 직원과 임의로 만든 근태만 사용하세요.

## 기술 스택

| 계층 | 도구 |
| --- | --- |
| UI | React 19, lucide-react, Motion |
| 언어 / 빌드 | TypeScript 5.8, Vite 6 |
| 스타일 | Tailwind CSS 4 (`@tailwindcss/vite`) |
| 스프레드시트 | `xlsx-js-style` (근태 가져오기, 서식 있는 통합 문서 내보내기) |
| PDF / ZIP | `jspdf`, `html2canvas-pro`, `jszip` |
| 날짜 | `date-fns` |
| 저장소 | 스키마 버전이 있고 검증되는 JSON을 사용하는 브라우저 `localStorage` |
| CI / 호스팅 | GitHub Actions (`Verify`: 타입 검사 + 빌드), Vercel SPA 리라이트 |

## 저장소 구조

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

## 범위

학원 급여를 정리하기 위한 로컬 우선 프로토타입입니다. 상용 인사·급여 서비스, 인증된 임금 법령 계산기, 세무 기관 연동 제품이 아닙니다.
