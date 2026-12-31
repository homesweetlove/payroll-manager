<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Payroll Manager — 学院助教薪资管理 · 薪资计算器

[![CI](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-localStorage-F59E0B)

**Payroll Manager**（Payroll Desk，조교급여대장）是一款基于浏览器的**薪资管理（payroll management）** Web 应用：导入学院助教与讲师的上下班 Excel，计算基本工资、周休津贴、夜间与公休日加班津贴以及扣款，并导出薪资台账 Excel 与工资明细 PDF。计算以按小时计的考勤为准，因此也可作为时薪助教或兼职薪资计算器使用。

数据不会发送到服务器，只保存在当前浏览器的 `localStorage` 中，并通过 JSON 文件备份与恢复。它不是经过法律准确性认证的薪资或税务系统。

## 功能

| 领域 | 作用 |
| --- | --- |
| 员工管理（조교 관리） | 姓名、职位、时薪、工作日标准排班、周休日、发薪日、银行账户、默认津贴（직책·자격·업무추진·출납·식대·기타·누락금）、离职日程与 D-day，以及可打印的 사직서/계약종료합의서 |
| 考勤导入（근태 가져오기） | 读取 `.xlsx`、`.xls` 或 `.csv`；按姓名将行匹配到已登记员工；规范化 Excel 序列时间以及如 `오후 6시 30분` 这样的韩语时间字符串 |
| 考勤核对（근태 확인） | 按记录切换休息、缺勤、带薪休假、公休日工作和夜间工作；将上下班时间对齐到计划时间的宽限吸附（默认 ±3 分钟）；按周设置周休津贴（自动 / 发放 / 不发放）及按比例天数 |
| 薪资计算（급여 계산） | 基本工资、周休津贴（주휴수당，每周工时 ≥ 15）、夜间津贴（22:00–06:00，+0.5×）、公休日工作津贴（+0.5×）、带薪休假工资、分项津贴 |
| 扣款（공제） | 自由职业者 3.3% 预扣（소득세 3.0% + 지방소득세 0.3%）、四大保险估算（국민연금·건강보험·장기요양·고용보험），或自定义税率 |
| 工资明细（임금명세서） | 按员工查看明细、下载单份 PDF、将全部明细 PDF 打包为一个 ZIP |
| 导出 | 带格式的多工作表 `.xlsx` 薪资台账、审计用 `.csv`、报告包 `.json`、员工备份与完整备份 `.json` |
| 仪表盘（대시보드） | 已保存的薪资历史、编辑已保存报告、按期间和学院查看审计、人工成本汇总、备份提醒 |

加班津贴（연장근로수당）**不会计算**：`PayrollCreation.tsx` 中的加班分支已禁用，存储金额保持为 0。

预设扣款税率是 `src/constants.ts` 中的常量。它们并不保证符合现行税务或保险规定。

## 工作流程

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

## 快速开始

需要与 Vite 6 兼容的 Node.js 和 npm（建议 Node.js 20+；CI 使用 Node.js 22）。

```bash
git clone https://github.com/homesweetlove/payroll-manager.git
cd payroll-manager
npm install
npm run dev
```

打开 `http://localhost:3000`。

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build
npm run preview  # Preview the production build
npm run clean    # Remove dist/
```

不需要 API 密钥或数据库。参见 [`.env.example`](./.env.example)。

### 典型流程

1. 在 **조교 관리** 中登记每位员工的时薪、标准排班和扣款类型。
2. 在 **급여 정산** 中输入学院名称并上传考勤电子表格。
3. 核对考勤，并调整休息、带薪休假、公休日/夜间工作、宽限时间和周休津贴。
4. 检查每位员工的应发工资、扣款和实发工资；如有需要，可按员工覆盖扣款类型。
5. 导出 `.xlsx` 薪资台账、工资明细 PDF，或报告 `.json` 包。
6. 在仪表盘中查看过往报告，并定期下载**完整 JSON 备份**。

### 考勤文件列

导入器读取**第一个工作表**，并跳过表头行。

| 列 | 字段 |
| --- | --- |
| A | 考勤日期（Excel 序列日期或日期字符串） |
| B | 员工姓名，必须与已登记员工完全一致 |
| E | 上班时间 |
| F | 下班时间 |

其他列会被忽略。缺少日期或姓名、或姓名未登记的行会被跳过。没有上下班时间或为 `-` 的行会标记为缺勤。

### 导出文件

- **Excel 工作簿（`.xlsx`）**：`대시보드`、`급여대장`、`직원별 상세명세`、`근태기록`；若提供上期对比，还包括 `전월대비 비교`。
- **PDF / ZIP**：一份工资明细，或将全部员工明细打包进一个 ZIP。
- **审计 CSV（`.csv`）**：从仪表盘审计视图下载的 `급여정산감사대장`。
- **JSON（`.json`）**：员工备份（全部或所选）、完整备份（员工 + 报告），以及包含设置和考勤的薪资报告包。

## 数据处理

员工记录可能包含居民登记号（주민등록번호）、银行账户、工资和考勤。

- 存储位置是浏览器 `localStorage`，**未加密**。能访问同一浏览器配置文件的任何人都可以读取。
- 导出的 JSON、Excel 和 PDF 文件可能包含个人数据。请勿提交真实员工文件。
- 清除浏览器数据或更换设备会删除已保存记录。请保留备份，并用示例数据测试恢复。
- 没有登录、访问控制或服务器端同步。
- 在发放真实工资之前，请自行对照每份明细核对资格、舍入、税务和保险规则。

演示时请只使用虚构员工和编造的考勤。

## 技术栈

| 层级 | 工具 |
| --- | --- |
| UI | React 19, lucide-react, Motion |
| 语言 / 构建 | TypeScript 5.8, Vite 6 |
| 样式 | Tailwind CSS 4 (`@tailwindcss/vite`) |
| 电子表格 | `xlsx-js-style`（考勤导入、带格式工作簿导出） |
| PDF / ZIP | `jspdf`, `html2canvas-pro`, `jszip` |
| 日期 | `date-fns` |
| 存储 | 使用带架构版本且经过校验的 JSON 的浏览器 `localStorage` |
| CI / 托管 | GitHub Actions（`Verify`：类型检查 + 构建）、Vercel SPA 重写 |

## 仓库结构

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

## 范围

这是一个用于整理学院薪资的本地优先原型。它不是生产级人事/薪资服务、经过认证的工资法计算器，也不是税务机关对接产品。
