<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Payroll Manager — 学院アシスタントの給与管理 · 給与計算機

[![CI](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-localStorage-F59E0B)

**Payroll Manager**（Payroll Desk、조교급여대장）は、学院のアシスタント・講師の出退勤 Excel を読み込み、基本給、週休手当、夜間・祝日の割増手当と控除を計算し、給与台帳の Excel と賃金明細書の PDF として書き出す、ブラウザベースの**給与管理（payroll management）**ウェブアプリです。時給制のアシスタントやアルバイトの給与計算機としても使えるよう、時間単位の勤怠を基準に計算します。

データはサーバーへ送信されず、使用中のブラウザの `localStorage` にのみ保存され、JSON ファイルでバックアップ・復元します。法的な正確性が認証された給与・税務システムではありません。

## 機能

| 領域 | 内容 |
| --- | --- |
| 従業員管理（조교 관리） | 氏名、職位、時給、平日の標準勤務表、週休日、支給日、銀行口座、既定手当（직책·자격·업무추진·출납·식대·기타·누락금）、退職予定と D-day、印刷用の 사직서/계약종료합의서 |
| 勤怠インポート（근태 가져오기） | `.xlsx`、`.xls`、`.csv` を読み込み、行を登録済み従業員の氏名と照合し、Excel のシリアル時刻と `오후 6시 30분` のような韓国語の時刻文字列を正規化 |
| 勤怠確認（근태 확인） | 記録ごとに休憩、欠勤、有給休暇、祝日出勤、夜間勤務を切り替え。出退勤時刻を予定時刻へ合わせる猶予スナップ（既定 ±3 分）。週ごとの週休手当設定（自動 / 支給 / 不支給）と日割日数 |
| 給与計算（급여 계산） | 基本給、週休手当（주휴수당、週の労働時間 ≥ 15）、夜間割増（22:00–06:00、+0.5×）、祝日出勤割増（+0.5×）、有給休暇手当、項目別手当 |
| 控除（공제） | フリーランス 3.3% 源泉徴収（소득세 3.0% + 지방소득세 0.3%）、四大保険の見積額（국민연금·건강보험·장기요양·고용보험）、またはカスタム税率 |
| 賃金明細書（임금명세서） | 従業員ごとの明細書、単一 PDF のダウンロード、全明細書を 1 つの ZIP にまとめた PDF |
| エクスポート | 書式付き複数シートの `.xlsx` 給与台帳、監査用 `.csv`、レポートパッケージ `.json`、従業員および完全バックアップ `.json` |
| ダッシュボード（대시보드） | 保存済み給与履歴、保存済みレポートの編集、期間と学院ごとの監査ビュー、人件費サマリー、バックアップのリマインダー |

時間外割増手当（연장근로수당）は**計算しません**。`PayrollCreation.tsx` の時間外分岐は無効で、保存される金額は 0 のままです。

既定の控除率は `src/constants.ts` の定数です。現行の税・保険規則への準拠を保証するものではありません。

## 仕組み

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

## クイックスタート

Vite 6 と互換性のある Node.js と npm が必要です（Node.js 20+ を推奨。CI は Node.js 22 を使用）。

```bash
git clone https://github.com/homesweetlove/payroll-manager.git
cd payroll-manager
npm install
npm run dev
```

`http://localhost:3000` を開きます。

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build
npm run preview  # Preview the production build
npm run clean    # Remove dist/
```

API キーやデータベースは不要です。[`.env.example`](./.env.example) を参照してください。

### 一般的な手順

1. **조교 관리**で、各従業員の時給、標準勤務表、控除種別を登録します。
2. **급여 정산**で学院名を入力し、勤怠スプレッドシートをアップロードします。
3. 勤怠を確認し、休憩、有給休暇、祝日・夜間勤務、猶予時間、週休手当を調整します。
4. 各従業員の総支給額、控除、手取りを確認し、必要なら従業員ごとに控除種別を上書きします。
5. `.xlsx` 給与台帳、賃金明細書 PDF、またはレポート `.json` パッケージを書き出します。
6. ダッシュボードで過去のレポートを確認し、**完全な JSON バックアップ**を定期的にダウンロードします。

### 勤怠ファイルの列

インポーターは**最初のワークシート**を読み、ヘッダー行をスキップします。

| 列 | フィールド |
| --- | --- |
| A | 勤怠日（Excel のシリアル日付または日付文字列） |
| B | 従業員名。登録済み従業員と完全に一致する必要があります |
| E | 出勤時刻 |
| F | 退勤時刻 |

その他の列は無視されます。日付または氏名が欠けている行、未登録の氏名の行はスキップされます。出退勤がない行、または `-` の行は欠勤としてマークされます。

### 書き出すファイル

- **Excel ブック（`.xlsx`）**: `대시보드`、`급여대장`、`직원별 상세명세`、`근태기록`。前期比較がある場合は `전월대비 비교` も含みます。
- **PDF / ZIP**: 賃金明細書 1 件、または全従業員の明細書を ZIP にまとめたもの。
- **監査 CSV（`.csv`）**: ダッシュボードの監査ビューからダウンロードする `급여정산감사대장`。
- **JSON（`.json`）**: 従業員バックアップ（全員または選択）、完全バックアップ（従業員 + レポート）、設定と勤怠を含む給与レポートパッケージ。

## データの取り扱い

従業員記録には住民登録番号（주민등록번호）、銀行口座、給与、勤怠が含まれることがあります。

- 保存先はブラウザの `localStorage` で、**暗号化されていません**。同じブラウザプロファイルにアクセスできる人は誰でも読めます。
- 書き出した JSON、Excel、PDF ファイルに個人データが含まれることがあります。実際の従業員ファイルをコミットしないでください。
- ブラウザデータを消去したり端末を切り替えたりすると、保存済みの記録は消えます。バックアップを保管し、サンプルデータで復元を試してください。
- ログイン、アクセス制御、サーバー側同期はありません。
- 実際の賃金を支払う前に、各明細書について支給要件、端数処理、税、保険の規則を自分で確認してください。

デモでは、架空の従業員と作成した勤怠のみを使用してください。

## 技術スタック

| 層 | ツール |
| --- | --- |
| UI | React 19, lucide-react, Motion |
| 言語 / ビルド | TypeScript 5.8, Vite 6 |
| スタイル | Tailwind CSS 4 (`@tailwindcss/vite`) |
| スプレッドシート | `xlsx-js-style`（勤怠インポート、書式付きブックのエクスポート） |
| PDF / ZIP | `jspdf`, `html2canvas-pro`, `jszip` |
| 日付 | `date-fns` |
| ストレージ | スキーマバージョン付きで検証される JSON を使うブラウザ `localStorage` |
| CI / ホスティング | GitHub Actions（`Verify`: 型チェック + ビルド）、Vercel SPA リライト |

## リポジトリ構成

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

## 対象範囲

学院の給与を整理するためのローカル優先プロトタイプです。本番の人事・給与サービス、認証された賃金法令計算機、税務当局との連携製品ではありません。
