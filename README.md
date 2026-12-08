# 🗄️ DBMS Visual Lab

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](./package.json)
[![React](https://img.shields.io/badge/React-18.3-61DAFB.svg?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF.svg?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC.svg?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Zustand](https://img.shields.io/badge/State-Zustand-orange.svg)](https://zustand-demo.pmnd.rs/)
[![Framer Motion](https://img.shields.io/badge/Animations-Framer_Motion-purple.svg)](https://www.framer.com/motion/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Netlify-00C7B7.svg?logo=netlify&logoColor=white)](https://dbmsvisuals.netlify.app)

> *"Master Databases Through Simulation — see how databases actually work under the hood."*

---

## 🔭 Overview

**DBMS Visual Lab** is an interactive, game-style learning platform built to make core Database Management System (DBMS) concepts intuitive through real-time visual simulations. Instead of reading static textbook diagrams, students and educators can watch SQL queries execute stage-by-stage, step through `UNF → 1NF → 2NF → 3NF` table decompositions with live dependency arrows, and design Entity-Relationship diagrams that compile directly into SQL schemas.

🌐 **Live Website:** [https://dbmsvisuals.netlify.app](https://dbmsvisuals.netlify.app)

<p align="center">
  <img src="docs/images/hero-home.jpg" alt="DBMS Visual Lab Home Hero" width="100%" />
</p>

---

## ✨ Key Features

### 🎬 Cinematic Intro & Gamified Dashboard
- **Animated Intro Splash** (`Hustlers Production Presents`) with smooth transition into the main workspace.
- **DBMS Mastery Tracker**: Tracks completed modules, earned **points**, and **badges** persisted in `localStorage`.
- **Synthesized Sound Effects**: Built-in Web Audio API sound engine (`src/sound/soundManager.js`) with a navbar mute/unmute toggle—no external audio files required.

<details>
<summary>📸 View Intro Splash & Simulation Modules Overview</summary>
<br />
<p align="center">
  <img src="docs/images/intro-splash.jpg" alt="Hustlers Production Intro Splash" width="49%" />
  <img src="docs/images/simulation-modules.png" alt="Simulation Modules Dashboard" width="49%" />
</p>
</details>

---

### 📊 SQL Query Visualizer (`/sql`)
Watch SQL queries come to life as data flows through an animated execution pipeline:
- **4-Stage Execution Pipeline**: `Table Scan` → `Filtering (WHERE)` → `Projection (SELECT)` → `Result Generation` (with `ORDER BY` support).
- **3 Built-in Datasets**: Switch between `Students`, `Employees`, and `Products`, each preloaded with curated example queries or custom SQL input.
- **Live Row Highlighting & Explanation Panel**: Inspect which rows are scanned, filtered out, or projected at every step.

<p align="center">
  <img src="docs/images/sql-visualizer.png" alt="SQL Query Visualizer" width="100%" />
</p>

---

### 🧬 Normalization Lab+ (`/normalization`)
An advanced interactive system designed for both **students** and **teachers** to master database normalization from `UNF` to `3NF`:
- **3 Learning Modes**:
  - **Learn Mode**: Step-by-step animated table decomposition (`UNF → 1NF → 2NF → 3NF`) with live explanations.
  - **Practice Mode**: Normalize tables interactively yourself.
  - **Quiz Mode**: Test your understanding of keys and normal forms.
- **Teacher Mode**: Slows down transitions (`0.5×` speed) for classroom demonstrations.
- **Functional Dependency & Key Inspector**: Automatically detects and color-codes Primary Keys, Partial Dependencies, and Transitive Dependencies with an interactive **Dependency Diagram**.
- **5 Built-in Datasets**:
  - `College Dataset` (`StudentCourses`)
  - `Company Dataset` (`EmployeeProjects`)
  - `E-Commerce Dataset` (`OrderDetails`)
  - `Hospital Dataset` (`PatientRecords`)
  - `Big Data Sales` (`GlobalSalesMetrics`)

<p align="center">
  <img src="docs/images/normalization-lab.jpg" alt="Normalization Lab+" width="100%" />
</p>

---

### 🔗 ER Diagram Builder (`/er-builder`)
Design relational schemas visually on an interactive drag-and-drop canvas:
- **Entities, Attributes & Relationships**: Create entities (with auto-generated Primary Keys), attach attributes, and link entities with `1:N` / cardinality relationships.
- **Interactive Canvas**: Drag nodes freely, inspect/edit properties in the **Property Editor**, or toggle **Maximize** mode for larger schemas.
- **One-Click Demo Presets**: Load `🎓 Univ Demo`, `🛒 Shop Demo`, or `🏥 Hosp Demo` templates instantly.
- **Auto-Generate SQL**: Compile your visual ER diagram directly into `CREATE TABLE` SQL statements.

<p align="center">
  <img src="docs/images/er-diagram-builder.png" alt="ER Diagram Builder" width="100%" />
</p>

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | React 18 (`react`, `react-dom`) |
| **Routing** | React Router DOM v6 |
| **State Management** | Zustand (`useSimulationStore`, `useNormalizationStore`) |
| **Animations** | Framer Motion |
| **Styling** | Tailwind CSS + PostCSS |
| **Build Tool** | Vite 5 |
| **Audio** | Web Audio API (procedural sound synthesis) |
| **Hosting** | Netlify (`netlify.toml`) |

---

## 📁 Project Structure

```text
DBMS-visual-Lab/
├── docs/
│   └── images/                  # README screenshots
├── public/                      # Static public assets
├── src/
│   ├── components/
│   │   ├── ExplanationPanel/    # Contextual step-by-step explanation cards
│   │   ├── IntroSplash/         # Animated startup splash screen
│   │   ├── Navbar/              # Top navigation, route links, points & sound toggle
│   │   ├── SimulationControls/  # Play/pause, step, and speed controls
│   │   └── StepPanel/           # Pipeline step progress sidebar
│   ├── pages/
│   │   ├── Home/                # Landing hero, mastery tracker & module cards
│   │   ├── SQLVisualizer/       # SQL execution pipeline simulator
│   │   ├── NormalizationLabAdvanced/
│   │   │   ├── components/      # VisualTable, DependencyArrows, PracticeMode, QuizMode, etc.
│   │   │   ├── engine/          # datasets.js, dependencyDetector.js, normalizationEngine.js
│   │   │   └── store/           # useNormalizationStore.js
│   │   └── ERDiagramBuilder/    # Drag-and-drop ER canvas & SQL DDL generator
│   ├── sound/
│   │   └── soundManager.js      # Web Audio API sound synthesizer
│   ├── store/
│   │   └── useSimulationStore.js# Global simulation & gamification state
│   ├── utils/
│   │   ├── queryParser.js       # SQL query parser & step generator
│   │   ├── simulationEngine.js  # Simulation helpers
│   │   ├── graphUtils.js        # Graph/diagram utilities
│   │   └── treeBuilder.js       # Tree structure utilities
│   ├── App.jsx                  # Root layout & React Router routes
│   ├── main.jsx                 # Application entry point
│   └── index.css                # Global styles & Tailwind directives
├── index.html
├── netlify.toml                 # Netlify build configuration (Node 20, dist/)
├── package.json
├── tailwind.config.js
└── vite.config.js
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** `>= 18` (Netlify config uses Node `20`)
- **npm**

### Installation & Local Development

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd DBMS-visual-Lab
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npx vite
   ```
   Open [http://localhost:5173](http://localhost:5173) in your browser.

### Production Build

```bash
npm run build
```
The production bundle is output to the `dist/` directory.

---

## ☁️ Deployment

This project is configured for **Netlify** via [`netlify.toml`](./netlify.toml):
- **Build command:** `npm run build`
- **Publish directory:** `dist`
- **Node version:** `20`

---

## 👥 Credits

Made by 
**Hustlers**.
**Madhav Khobare**
