# 📂 Project Reports & Deliverables

This section contains all official documentation, progress reports, and technical test results for the **ImportMath Health AI** project.

---
🏆 Final Submission Documents

* 📄 **[Final Project Report (PDF)]
[SENG430-IMPORTMATH-FINAL-REPORT.pdf](https://github.com/user-attachments/files/27306591/SENG430-IMPORTMATH-FINAL-REPORT.pdf)
: Executive summary detailing architecture, decisions, challenges (Subgroup Bias), and lessons learned.

    📊 [Sprint, Jira & Figma Portfolio (PDF)]
[IMPORT MATH- FINAL REPORT.pdf](https://github.com/user-attachments/files/27306593/IMPORT.MATH-.FINAL.REPORT.pdf)
: Comprehensive archive including Sprint Velocity Reports, Cumulative Flow Diagrams, end-to-end Figma UI prototypes, and all sprints' test metrics and burndown charts.
## ⚙️ Sprint 3: Training & Evaluation (Week 7)
*Focus: Building the model training pipeline and evaluation metrics.* [cite: 18]

**[Weekly Progress Report - Sprint 3 (PDF)]
[ImportMath-WeeklyReport(Sprint 3)-1.pdf](https://github.com/user-attachments/files/26722932/ImportMath-WeeklyReport.Sprint.3.-1.pdf)

***[Technical Test Report - Sprint 3 (PDF)]
[ImportMath-Test Report(Sprint-3)-1.pdf](https://github.com/user-attachments/files/26722936/ImportMath-Test.Report.Sprint-3.-1.pdf)
**: Performance metrics for training latency and UI responsiveness. [cite: 4, 19, 94]

---
## 🚀 Sprint 4: Explainability & Ethics (Week 9)
*Focus: Implementing Step 6 (Explainability) and Step 7 (Ethics & Bias).* [cite: 110, 240]

**[Weekly Progress Report - Sprint 4 (PDF)]
[ImportMath-WeeklyReport-Sprint4.pdf](https://github.com/user-attachments/files/26722941/ImportMath-WeeklyReport-Sprint4.pdf)
**: Team velocity, completed stories, and Sprint 5 planning. 
***[Full Pipeline Test Report - Sprint 4 (PDF)]
[ImportMath-TestReport-Sprint4.pdf](https://github.com/user-attachments/files/26722958/ImportMath-TestReport-Sprint4.pdf)
**: End-to-end verification of Steps 1-7, bias detection accuracy, and clinical language audit. 
### 🏆 Sprint 5: User Testing & Final Polish (Week 10)
**Focus:** Usability testing with a non-CS participant, Docker optimization, and Lighthouse score perfection.
* 📄 **[Weekly Progress Report - Sprint 5 (PDF)]:
[ImportMath-WeeklyReport-Sprint5.pdf](https://github.com/user-attachments/files/27182777/ImportMath-WeeklyReport-Sprint5.pdf)
 Final burndown, Docker startup time (8s), and overall metrics.
* 📊 **[Usability Test Report (PDF)]
[ImportMath - Usability Testing Protocol.pdf](https://github.com/user-attachments/files/27306599/ImportMath.-.Usability.Testing.Protocol.pdf)
: Participant profile, 7/7 task completion table, and SUS Score (85).
* 🎥 **[Usability Test Video (MP4)]: Screen recording of the participant completing Steps 1-7 independently.
* 📈 **[Lighthouse Audit Report (PDF)]
[lighthouse_test.pdf](https://github.com/user-attachments/files/27306601/lighthouse_test.pdf)
: Official proof of 100 Performance, 100 Accessibility, 100 Best Practices, and 91 SEO scores.

#### 🛠️ Accessibility Fix Log (Sprint 5)
To achieve our perfect 100/100 Lighthouse Accessibility and Performance scores, the following optimizations were implemented during Sprint 5:
* **Resolved Render-Blocking Requests:** Added `&display=swap` and `preconnect` directives to Google Fonts in `index.html` to eliminate Largest Contentful Paint (LCP) delays.
* **Improved Color Contrast:** Adjusted text and background hex codes across the UI to strictly meet WCAG AA standards.
* **ARIA Labels & Alt Tags:** Ensured all UI interactive elements, icons, and buttons possess accessible names for screen readers.
---