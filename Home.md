# System Architecture

## Overview
HEALTH-AI is built with a layered backend architecture and a component-based frontend design to ensure modularity, scalability, and a seamless 7-step educational experience. The system is optimized to deliver a clinical machine learning journey within a target 45-minute timeframe.

### Backend Layers
The backend is developed using FastAPI and follows SOLID principles to maintain a clean separation of concerns:
*   **API Layer:** Defines the `/api/v1` prefix and handles all incoming HTTP requests and response formatting.
*   **Service Layer:** Acts as the bridge between the API and ML logic, managing business rules and session-based data handling.
*   **ML Core Layer:** A specialized module for Scikit-learn integrations, responsible for data preprocessing (SMOTE, Normalization) and model training/evaluation.

### Frontend Design
The user interface is powered by React 18 and Vite, utilizing a component-based architecture tailored for high-performance visualization.
*   **Feature-Based Structure:** UI components are organized by the 7 educational steps (e.g., `features/context`, `features/ethics`).
*   **Mathematical Depth:** Integrated tools for overfitting control and detailed data distribution visualizations.
*   **UX Standards:** Designed to reach a Lighthouse accessibility score of ≥ 80 with a "Green Theme" medical aesthetic.

### Execution Flow
The platform follows a strictly defined data flow to ensure independent execution of complex ML tasks:
*   **User Interaction:** Frontend Step → API → Service → ML Engine → JSON Response.
*   **Independent Services:** Explainability (XAI), fairness audits, and certificate generation are triggered as independent services after model evaluation is complete.
*   **Asynchronous Processing:** Model training is handled asynchronously to prevent UI freezing, returning a `task_id` for status polling.

### Technical Constraints
*   **File Size:** A strict system limit of 50 MB for custom CSV uploads.
*   **State Management:** Current state is stored in-memory for fast session handling during the educational simulation.
*   **Quality Gate:** Every feature undergoes QA validation before merging to ensure code integrity.

---

# 📂 Project Reports & Deliverables

This section contains all official documentation, progress reports, and technical test results for the **ImportMath Health AI** project.

## 🏆 Final Submission Documents
*   📄 **[Final Project Report (PDF)](https://github.com/user-attachments/files/27306591/SENG430-IMPORTMATH-FINAL-REPORT.pdf):** Executive summary detailing architecture, decisions, challenges (Subgroup Bias), and lessons learned.
*   📊 **[Sprint, Jira & Figma Portfolio (PDF)](https://github.com/user-attachments/files/27306593/IMPORT.MATH-.FINAL.REPORT.pdf):** Comprehensive archive including Sprint Velocity Reports, Cumulative Flow Diagrams, end-to-end Figma UI prototypes, and all sprints' test metrics and burndown charts.

## 🏗️ Sprint 1: Foundation & Clinical Context
*Focus: Project repository setup, Figma UI wireframes, domain coverage plan, and initial clinical context definition.*
*   📄 **[Weekly Progress Report - Sprint 1 (PDF)](
[SENG-430- IMPORTMATH-2.pdf](https://github.com/user-attachments/files/27306773/SENG-430-.IMPORTMATH-2.pdf)**

## 🧹 Sprint 2: Data Exploration & Preparation (Week 4)
*Focus: Implementing CSV upload, target mapping, handling missing values, normalization, and SMOTE for class imbalance.*
*   📄 **[Weekly Progress Report - Sprint 2 (PDF)](
[ImportMath_WeeklyReport-1.pdf](https://github.com/user-attachments/files/27306782/ImportMath_WeeklyReport-1.pdf))**

## ⚙️ Sprint 3: Training & Evaluation (Week 7)
*Focus: Building the model training pipeline and evaluation metrics.*
*   📄 **[Weekly Progress Report - Sprint 3 (PDF)](https://github.com/user-attachments/files/26722932/ImportMath-WeeklyReport.Sprint.3.-1.pdf)**
*   📈 **[Technical Test Report - Sprint 3 (PDF)](https://github.com/user-attachments/files/26722936/ImportMath-Test.Report.Sprint-3.-1.pdf):** Performance metrics for training latency and UI responsiveness.

## 🚀 Sprint 4: Explainability & Ethics (Week 9)
*Focus: Implementing Step 6 (Explainability) and Step 7 (Ethics & Bias).*
*   📄 **[Weekly Progress Report - Sprint 4 (PDF)](https://github.com/user-attachments/files/26722941/ImportMath-WeeklyReport-Sprint4.pdf):** Team velocity, completed stories, and Sprint 5 planning.
*   📈 **[Full Pipeline Test Report - Sprint 4 (PDF)](https://github.com/user-attachments/files/26722958/ImportMath-TestReport-Sprint4.pdf):** End-to-end verification of Steps 1-7, bias detection accuracy, and clinical language audit.

## 💎 Sprint 5: User Testing & Final Polish (Week 10)
*Focus: Usability testing with a non-CS participant, Docker optimization, and Lighthouse score perfection.*
*   📄 **[Weekly Progress Report - Sprint 5 (PDF)](https://github.com/user-attachments/files/27182777/ImportMath-WeeklyReport-Sprint5.pdf):** Final burndown, Docker startup time (8s), and overall metrics.
*   📊 **[Usability Test Report (PDF)](https://github.com/user-attachments/files/27306599/ImportMath.-.Usability.Testing.Protocol.pdf):** Participant profile, 7/7 task completion table, and SUS Score (85).
*   🎥 **[Usability Test Video (MP4)]:** Screen recording of the participant completing Steps 1-7 independently.
*   📈 **[Lighthouse Audit Report (PDF)](https://github.com/user-attachments/files/27306601/lighthouse_test.pdf):** Official proof of 100 Performance, 100 Accessibility, 100 Best Practices, and 91 SEO scores.

### 🛠️ Accessibility Fix Log (Sprint 5)
To achieve our perfect 100/100 Lighthouse Accessibility and Performance scores, the following optimizations were implemented during Sprint 5:
*   **Resolved Render-Blocking Requests:** Added `&display=swap` and `preconnect` directives to Google Fonts in `index.html` to eliminate Largest Contentful Paint (LCP) delays.
*   **Improved Color Contrast:** Adjusted text and background hex codes across the UI to strictly meet WCAG AA standards.
*   **ARIA Labels & Alt Tags:** Ensured all UI interactive elements, icons, and buttons possess accessible names for screen readers.