<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Payroll Manager — gestión de nómina de asistentes de academia · calculadora salarial

[![CI](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-localStorage-F59E0B)

**Payroll Manager** (Payroll Desk, 조교급여대장) es una aplicación web de **gestión de nómina (payroll management)** en el navegador que importa el Excel de entradas y salidas de asistentes e instructores de academia, calcula el salario base, el plus de descanso semanal, los recargos nocturnos y de festivos y las deducciones, y exporta el libro de nómina en Excel y los recibos de salario en PDF. Calcula a partir de la asistencia por horas, de modo que también puede usarse como calculadora salarial para asistentes o trabajadores a tiempo parcial pagados por hora.

Los datos no se envían a un servidor: se guardan solo en el `localStorage` del navegador en uso y se respaldan y restauran con archivos JSON. No es un sistema de nómina o fiscal con exactitud legal certificada.

## Funciones

| Área | Qué hace |
| --- | --- |
| Gestión de empleados (조교 관리) | Nombre, puesto, salario por hora, horario estándar de días laborables, día de descanso semanal, día de pago, cuenta bancaria, pluses predeterminados (직책·자격·업무추진·출납·식대·기타·누락금), calendario de baja con D-day y 사직서/계약종료합의서 imprimibles |
| Importación de asistencia (근태 가져오기) | Lee `.xlsx`, `.xls` o `.csv`; asocia las filas con empleados registrados por nombre; normaliza horas seriales de Excel y cadenas horarias en coreano como `오후 6시 30분` |
| Revisión de asistencia (근태 확인) | Activa o desactiva descansos, ausencia, permiso retribuido, trabajo en festivo y trabajo nocturno por registro; ajuste de entrada/salida a la hora programada con un periodo de gracia (por defecto ±3 min); configuración del plus de descanso semanal por semana (auto / pagar / no pagar) con días prorrateados |
| Cálculo de nómina (급여 계산) | Salario base, plus de descanso semanal (주휴수당, horas semanales ≥ 15), recargo nocturno (22:00–06:00, +0.5×), recargo por trabajo en festivo (+0.5×), pago de permiso retribuido, pluses desglosados |
| Deducciones (공제) | Retención del 3.3% para autónomos (소득세 3.0% + 지방소득세 0.3%), estimaciones de los cuatro seguros principales (국민연금·건강보험·장기요양·고용보험) o una tasa personalizada |
| Recibos de salario (임금명세서) | Recibo por empleado, descarga de un PDF, todos los recibos como PDF en un ZIP |
| Exportaciones | Libro de nómina `.xlsx` con varias hojas y formato, `.csv` de auditoría, paquete de informe `.json`, `.json` de empleados y de copia de seguridad completa |
| Panel (대시보드) | Historial de nóminas guardadas, edición de un informe guardado, vista de auditoría por periodo y academia, resumen de costes laborales, recordatorio de copia de seguridad |

El recargo por horas extra (연장근로수당) **no** se calcula: la rama de horas extra en `PayrollCreation.tsx` está desactivada y el importe almacenado permanece en 0.

Las tasas de deducción predefinidas son constantes en `src/constants.ts`. No garantizan el cumplimiento de las normas fiscales o de seguros vigentes.

## Cómo funciona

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

## Inicio rápido

Requiere Node.js y npm compatibles con Vite 6 (se recomienda Node.js 20+; CI usa Node.js 22).

```bash
git clone https://github.com/homesweetlove/payroll-manager.git
cd payroll-manager
npm install
npm run dev
```

Abra `http://localhost:3000`.

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build
npm run preview  # Preview the production build
npm run clean    # Remove dist/
```

No se necesita clave de API ni base de datos. Consulte [`.env.example`](./.env.example).

### Flujo habitual

1. En **조교 관리**, registre a cada empleado con salario por hora, horario estándar y tipo de deducción.
2. En **급여 정산**, introduzca el nombre de la academia y cargue la hoja de asistencia.
3. Revise la asistencia y ajuste descansos, permiso retribuido, trabajo en festivo/nocturno, el periodo de gracia y el plus de descanso semanal.
4. Compruebe el bruto, las deducciones y el neto de cada empleado; si hace falta, cambie el tipo de deducción por empleado.
5. Exporte el libro de nómina `.xlsx`, los PDF de recibos de salario o el paquete de informe `.json`.
6. En el panel, revise informes anteriores y descargue con regularidad una **copia de seguridad JSON completa**.

### Columnas del archivo de asistencia

El importador lee la **primera hoja** y omite la fila de encabezado.

| Columna | Campo |
| --- | --- |
| A | Fecha de asistencia (fecha serial de Excel o cadena de fecha) |
| B | Nombre del empleado; debe coincidir exactamente con un empleado registrado |
| E | Hora de entrada |
| F | Hora de salida |

Las demás columnas se ignoran. Se omiten las filas sin fecha o nombre, o con un nombre no registrado. Una fila sin entrada/salida, o con `-`, se marca como ausencia.

### Archivos exportados

- **Libro de Excel (`.xlsx`)**: `대시보드`, `급여대장`, `직원별 상세명세`, `근태기록`, más `전월대비 비교` cuando se aporta una comparación con el periodo anterior.
- **PDF / ZIP**: un recibo de salario, o todos los recibos de empleados agrupados en un ZIP.
- **CSV de auditoría (`.csv`)**: `급여정산감사대장` descargado desde la vista de auditoría del panel.
- **JSON (`.json`)**: copia de empleados (todos o seleccionados), copia completa (empleados + informes) y paquete de informe de nómina con ajustes y asistencia.

## Tratamiento de datos

Los registros de empleados pueden incluir números de registro de residente (주민등록번호), cuentas bancarias, salarios y asistencia.

- El almacenamiento es el `localStorage` del navegador, **sin cifrar**. Cualquiera con acceso al mismo perfil del navegador puede leerlo.
- Los archivos JSON, Excel y PDF exportados pueden contener datos personales. No haga commit de archivos reales de empleados.
- Borrar los datos del navegador o cambiar de dispositivo elimina los registros guardados. Conserve copias de seguridad y pruebe las restauraciones con datos de ejemplo.
- No hay inicio de sesión, control de acceso ni sincronización en el servidor.
- Antes de pagar salarios reales, compruebe usted mismo en cada recibo los requisitos, el redondeo y las normas fiscales y de seguros.

Para demostraciones, use solo empleados ficticios y asistencia inventada.

## Stack técnico

| Capa | Herramientas |
| --- | --- |
| UI | React 19, lucide-react, Motion |
| Lenguaje / build | TypeScript 5.8, Vite 6 |
| Estilos | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Hojas de cálculo | `xlsx-js-style` (importación de asistencia, exportación de libro con formato) |
| PDF / ZIP | `jspdf`, `html2canvas-pro`, `jszip` |
| Fechas | `date-fns` |
| Almacenamiento | `localStorage` del navegador con JSON versionado por esquema y validado |
| CI / hosting | GitHub Actions (`Verify`: comprobación de tipos + build), reescrituras SPA de Vercel |

## Estructura del repositorio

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

## Alcance

Un prototipo local-first para organizar la nómina de una academia. No es un servicio de RR. HH./nómina en producción, una calculadora certificada de legislación salarial ni una integración con la autoridad fiscal.
