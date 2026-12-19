<div align="center">

# BEYOND THE SIGNAL

### An Interactive Research Proposal on Physiological Stress Detection

**Optimizing Random Forest Performance for Stress Detection Using the WESAD Dataset**

A cinematic, scroll-driven presentation exploring wearable physiological signals, machine learning, and a research plan for evaluating stress classification.

[![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)](https://vite.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-f7df1e?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GitHub Pages](https://img.shields.io/badge/Status-GitHub%20Pages-222?logo=github)](https://achmadnabillaabas.github.io/cinematic_wesad/)

[Open the presentation](https://achmadnabillaabas.github.io/cinematic_wesad/) · [Explore the repository](https://github.com/achmadnabillaabas/cinematic_wesad)

</div>

> **Research proposal presentation — not a clinical tool.** This website presents a proposed study; it does not perform real-time stress prediction, provide a diagnosis, or report validated experimental results.

## Table of Contents

- [About the Project](#about-the-project)
- [Research Overview](#research-overview)
- [Dataset](#dataset)
- [Research Methodology](#research-methodology)
- [Experimental Design](#experimental-design)
- [Website Features](#website-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Project Status](#project-status)
- [Researcher](#researcher)
- [License](#license)

## About the Project

**BEYOND THE SIGNAL** is an interactive website for presenting a research proposal on stress detection from physiological signals. It turns the proposal into a structured visual experience rather than a conventional document or slide deck, using cinematic styling, scroll-based storytelling, and interactive navigation.

The presentation guides visitors through the research context, problem and gap, WESAD dataset, physiological signals, proposed Random Forest approach, methodology, experimental design, and evaluation plan. Its purpose is to communicate the study clearly; the website itself is not a stress-detection application.

## Research Overview

| Aspect | Description |
| --- | --- |
| Research focus | Stress detection from physiological signals |
| Dataset | WESAD — Wearable Stress and Affect Detection |
| Main algorithm | Random Forest |
| Objective | Optimize and evaluate Random Forest classification of stress and non-stress conditions |
| Approach | Machine learning with experimental evaluation, including subject-wise assessment |

## Dataset

The research configuration described in this presentation uses the WESAD dataset as follows:

| Dataset characteristic | Configuration |
| --- | --- |
| Original subjects | 17 |
| Valid subjects | 15; S1 and S12 are excluded |
| Total windows | 526 |
| Non-Stress | 369 windows (70.15%) |
| Stress | 157 windows (29.85%) |

### Label grouping

| Original condition | Binary label |
| --- | --- |
| Baseline | Non-Stress |
| Amusement | Non-Stress |
| Stress | Stress |
| Transition | Excluded |
| Meditation | Excluded |

### Physiological signals

| Signal | Modality | Sampling rate |
| --- | --- | --- |
| EDA | Electrodermal activity | 4 Hz |
| BVP | Blood volume pulse | 64 Hz |
| TEMP | Skin temperature | 4 Hz |
| ACC | Accelerometer, three axes | 32 Hz |

The waveforms shown in the presentation are explicitly illustrative visualizations, not recordings or measurements from WESAD.

## Research Methodology

The research follows the CRISP-DM lifecycle. The proposal website currently presents the following phases:

| Phase | Role in this study |
| --- | --- |
| Business Understanding | Define the stress-classification problem, research objectives, and evaluation needs. |
| Data Understanding | Examine WESAD subjects, conditions, labels, and physiological signals. |
| Data Preparation | Select eligible data, prepare binary labels, create windows, and extract features. |
| Modeling | Build and compare Random Forest configurations A–D. |
| Evaluation | Assess classification performance using appropriate metrics and subject-wise testing. |

The website also contains a **Deployment** phase that describes a Streamlit prototype as a planned research output. This is a proposal-stage plan, not a feature implemented by this React website.

## Experimental Design

Four proposed Random Forest scenarios are presented:

| Model | Split strategy | Configuration | Purpose |
| --- | --- | --- | --- |
| A | Random split, 80:20 | Default Random Forest; no class weighting | Baseline comparison |
| B | Subject-wise | Default Random Forest; no class weighting | Examine evaluation across separate subjects |
| C | Subject-wise | `class_weight="balanced"`; default Random Forest | Examine the contribution of class weighting |
| D | Subject-wise | `class_weight="balanced"`; `GridSearchCV` | Examine hyperparameter optimization |

For subject-wise evaluation, each iteration uses 11 training subjects, 3 testing subjects, and leaves 1 subject unused. The design specifies five evaluation iterations.

### Model D search configuration

- **Cross-validation:** Stratified Group 5-Fold Cross-Validation
- **Primary search metric:** F1-score
- **Class weighting:** Fixed to `balanced`
- **Parameter combinations:** 216
- **Grid-search fits:** 1,080 per iteration

| Hyperparameter | Candidate values |
| --- | --- |
| `n_estimators` | `100`, `200`, `300` |
| `max_depth` | `None`, `10`, `20`, `30` |
| `min_samples_split` | `2`, `5`, `10` |
| `min_samples_leaf` | `1`, `2`, `4` |
| `max_features` | `sqrt`, `log2` |

The values above describe the proposed experimental configuration; they are not model results.

## Website Features

The source code implements an 11-scene presentation:

1. Opening
2. Background
3. Research Problem
4. Research Gap
5. Dataset
6. Physiological Signals
7. Proposed Method
8. Research Methodology
9. Experimental Design
10. Evaluation
11. Closing

Implemented interactions include:

- Smooth, scroll-based scene navigation with active-scene tracking and a progress indicator.
- A scene index menu, side-dot navigation, and previous/next controls.
- Keyboard navigation: `ArrowRight` or `Space` for next, `ArrowLeft` for previous, `Home` and `End` for first and last scenes, `M` to toggle the menu, and `F` to toggle fullscreen.
- Fullscreen control in the presentation header.
- Interactive CRISP-DM phase selection and experiment-model selection, with animated content transitions.
- Responsive layouts and illustrative signal-wave visuals.

## Tech Stack

| Technology | Version in `package.json` | Usage in this project |
| --- | --- | --- |
| React | `^19.3.1` | UI components and state |
| Vite | `^8.4.3` | Development server and production build |
| JavaScript (ES modules) | — | Application source |
| CSS | — | Presentation styling and layout |
| Lenis | `^1.3.32` | Smooth scrolling |
| Framer Motion | `^15.0.3` | Animated phase and experiment transitions |
| Lucide React | `^1.94.0` | Interface icons |
| GSAP | `^3.15.1` | Installed dependency; not imported by the current application source |
| Recharts | `^3.11.3` | Installed dependency; not imported by the current application source |
| Tailwind CSS | `^4.3.5` | CSS tooling via the Vite plugin and stylesheet import |
| Oxlint | `^1.97.0` | Lint script |

**GSAP ScrollTrigger is not configured or used in the current source code.** Scene tracking is implemented with the browser's `IntersectionObserver`, while scrolling is handled with Lenis and native `scrollIntoView` calls.

## Project Structure

```text
cinematic_wesad/
├── .github/
│   └── workflows/
│       └── pages.yml       # GitHub Pages build and deployment workflow
├── public/
│   ├── favicon.svg         # Browser favicon
│   └── icons.svg           # Public SVG icon asset
├── src/
│   ├── assets/
│   │   ├── hero.png        # Image asset
│   │   ├── react.svg       # SVG asset
│   │   └── vite.svg        # SVG asset
│   ├── App.css             # App stylesheet
│   ├── App.jsx             # Presentation scenes and interactions
│   ├── index.css           # Additional stylesheet
│   ├── main.jsx            # React entry point
│   └── styles.css          # Main presentation styles
├── .gitignore
├── .oxlintrc.json          # Oxlint configuration
├── index.html              # Vite HTML entry point
├── package.json            # Dependencies and npm scripts
├── package-lock.json       # npm dependency lockfile
└── vite.config.js          # Vite and GitHub Pages base configuration
```

## Installation and Setup

### Requirements

- Node.js compatible with Vite 8 (Node.js 20.19+ or 22.12+ recommended)
- npm

### Run locally

```bash
git clone https://github.com/achmadnabillaabas/cinematic_wesad.git
cd cinematic_wesad
npm install
npm run dev
```

Open the local URL printed by Vite in the terminal (typically `http://localhost:5173/`).

### Available scripts

```bash
npm run dev    # Start the local development server
npm run lint   # Run Oxlint
npm run build  # Create the production build in dist/
npm run preview # Preview the production build locally
```

## Project Status

This repository contains a presentation website for a **research proposal**. Its scenes communicate the planned dataset configuration, methodology, experimental scenarios, and evaluation metrics. They do not establish that the planned experiments have been run.

No validated experimental results or model-performance scores are reported here. Results should only be added after the experiments have been conducted and independently checked. This website does not provide clinical assessment or real-time stress detection.

## Researcher

**Achmad Nabilla Abas**\
Program: **Information Systems**\
Faculty: **Faculty of Engineering and Computer Science**\
Year: **2026**

## License

No `LICENSE` file is currently present in the repository. **The project license has not been specified.**
