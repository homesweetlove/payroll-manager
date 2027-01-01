<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# Payroll Manager — gestion de paie des assistants d’académie · calculateur de salaire

[![CI](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/payroll-manager/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-localStorage-F59E0B)

**Payroll Manager** (Payroll Desk, 조교급여대장) est une application web de **gestion de paie (payroll management)** dans le navigateur. Elle importe le fichier Excel de pointage des assistants et enseignants d’académie, calcule le salaire de base, l’indemnité de repos hebdomadaire, les majorations de nuit et de jour férié ainsi que les retenues, puis exporte le livre de paie Excel et les bulletins de salaire PDF. Le calcul s’appuie sur une présence horaire, de sorte que l’outil peut aussi servir de calculateur de salaire pour des assistants ou extras payés à l’heure.

Les données ne sont pas envoyées à un serveur : elles restent uniquement dans le `localStorage` du navigateur utilisé, avec sauvegarde et restauration par fichier JSON. Ce n’est pas un système de paie ou fiscal dont l’exactitude juridique est certifiée.

## Fonctionnalités

| Domaine | Rôle |
| --- | --- |
| Gestion des employés (조교 관리) | Nom, poste, salaire horaire, planning standard en semaine, jour de repos hebdomadaire, jour de paie, compte bancaire, indemnités par défaut (직책·자격·업무추진·출납·식대·기타·누락금), calendrier de départ avec D-day et 사직서/계약종료합의서 imprimables |
| Import de présence (근태 가져오기) | Lit `.xlsx`, `.xls` ou `.csv` ; associe les lignes aux employés enregistrés par nom ; normalise les heures sérielles Excel et les chaînes horaires coréennes telles que `오후 6시 30분` |
| Contrôle de présence (근태 확인) | Active ou désactive pauses, absence, congé payé, travail un jour férié et travail de nuit par enregistrement ; alignement des heures d’arrivée/départ sur l’horaire prévu avec une période de grâce (par défaut ±3 min) ; réglage de l’indemnité de repos hebdomadaire par semaine (auto / payer / ne pas payer) avec jours au prorata |
| Calcul de paie (급여 계산) | Salaire de base, indemnité de repos hebdomadaire (주휴수당, heures hebdomadaires ≥ 15), majoration de nuit (22:00–06:00, +0.5×), majoration de travail un jour férié (+0.5×), rémunération du congé payé, indemnités détaillées |
| Retenues (공제) | Retenue de 3.3% pour les indépendants (소득세 3.0% + 지방소득세 0.3%), estimations des quatre assurances principales (국민연금·건강보험·장기요양·고용보험), ou un taux personnalisé |
| Bulletins de salaire (임금명세서) | Bulletin par employé, téléchargement d’un PDF, tous les bulletins en PDF dans un ZIP |
| Exports | Classeur de paie `.xlsx` multi-feuilles mis en forme, `.csv` d’audit, paquet de rapport `.json`, `.json` employés et sauvegarde complète |
| Tableau de bord (대시보드) | Historique de paie enregistré, modification d’un rapport enregistré, vue d’audit par période et académie, synthèse des coûts de main-d’œuvre, rappel de sauvegarde |

La majoration d’heures supplémentaires (연장근로수당) n’est **pas** calculée : la branche heures supplémentaires dans `PayrollCreation.tsx` est désactivée et le montant stocké reste 0.

Les taux de retenue prédéfinis sont des constantes dans `src/constants.ts`. Ils ne garantissent pas la conformité aux règles fiscales ou d’assurance en vigueur.

## Fonctionnement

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

## Démarrage rapide

Nécessite Node.js et npm compatibles avec Vite 6 (Node.js 20+ recommandé ; la CI utilise Node.js 22).

```bash
git clone https://github.com/homesweetlove/payroll-manager.git
cd payroll-manager
npm install
npm run dev
```

Ouvrez `http://localhost:3000`.

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build
npm run preview  # Preview the production build
npm run clean    # Remove dist/
```

Aucune clé d’API ni base de données n’est requise. Voir [`.env.example`](./.env.example).

### Parcours type

1. Dans **조교 관리**, enregistrez chaque employé avec salaire horaire, planning standard et type de retenue.
2. Dans **급여 정산**, saisissez le nom de l’académie et téléversez le tableur de présence.
3. Contrôlez la présence et ajustez pauses, congé payé, travail férié/de nuit, la période de grâce et l’indemnité de repos hebdomadaire.
4. Vérifiez le brut, les retenues et le net de chaque employé ; au besoin, remplacez le type de retenue par employé.
5. Exportez le classeur de paie `.xlsx`, les PDF de bulletins de salaire, ou le paquet de rapport `.json`.
6. Sur le tableau de bord, consultez les rapports passés et téléchargez régulièrement une **sauvegarde JSON complète**.

### Colonnes du fichier de présence

L’importeur lit la **première feuille** et ignore la ligne d’en-tête.

| Colonne | Champ |
| --- | --- |
| A | Date de présence (date sérielle Excel ou chaîne de date) |
| B | Nom de l’employé, doit correspondre exactement à un employé enregistré |
| E | Heure d’arrivée |
| F | Heure de départ |

Les autres colonnes sont ignorées. Les lignes sans date ou nom, ou avec un nom non enregistré, sont ignorées. Une ligne sans arrivée/départ, ou avec `-`, est marquée absente.

### Fichiers exportés

- **Classeur Excel (`.xlsx`)** : `대시보드`, `급여대장`, `직원별 상세명세`, `근태기록`, plus `전월대비 비교` lorsqu’une comparaison avec la période précédente est fournie.
- **PDF / ZIP** : un bulletin de salaire, ou tous les bulletins employés regroupés dans un ZIP.
- **CSV d’audit (`.csv`)** : `급여정산감사대장` téléchargé depuis la vue d’audit du tableau de bord.
- **JSON (`.json`)** : sauvegarde employés (tous ou sélectionnés), sauvegarde complète (employés + rapports), et paquet de rapport de paie avec réglages et présence.

## Traitement des données

Les fiches employés peuvent inclure des numéros d’enregistrement de résident (주민등록번호), des comptes bancaires, la paie et la présence.

- Le stockage est le `localStorage` du navigateur, **non chiffré**. Toute personne ayant accès au même profil de navigateur peut le lire.
- Les fichiers JSON, Excel et PDF exportés peuvent contenir des données personnelles. Ne committez pas de vrais fichiers d’employés.
- Effacer les données du navigateur ou changer d’appareil supprime les enregistrements sauvegardés. Conservez des sauvegardes et testez les restaurations avec des données d’exemple.
- Il n’y a ni connexion, ni contrôle d’accès, ni synchronisation côté serveur.
- Avant de verser de vrais salaires, vérifiez vous-même sur chaque bulletin l’éligibilité, l’arrondi, et les règles fiscales et d’assurance.

Pour les démonstrations, n’utilisez que des employés fictifs et une présence inventée.

## Stack technique

| Couche | Outils |
| --- | --- |
| UI | React 19, lucide-react, Motion |
| Langage / build | TypeScript 5.8, Vite 6 |
| Styles | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Tableurs | `xlsx-js-style` (import de présence, export de classeur mis en forme) |
| PDF / ZIP | `jspdf`, `html2canvas-pro`, `jszip` |
| Dates | `date-fns` |
| Stockage | `localStorage` du navigateur avec JSON versionné par schéma et validé |
| CI / hébergement | GitHub Actions (`Verify` : contrôle de types + build), réécritures SPA Vercel |

## Structure du dépôt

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

## Périmètre

Un prototype local-first pour organiser la paie d’une académie. Ce n’est pas un service RH/paie de production, un calculateur certifié du droit salarial, ni une intégration avec l’administration fiscale.
