# 📂 Project Reports & Deliverables

This section contains all official documentation, progress reports, and technical test results for the **ImportMath Health AI** project.

---
## ⚙️ Sprint 3: Training & Evaluation (Week 7)
[cite_start]*Focus: Building the model training pipeline and evaluation metrics.* [cite: 18]

* [cite_start]**[Weekly Progress Report - Sprint 3 (PDF)]
[ImportMath-WeeklyReport(Sprint 3)-1.pdf](https://github.com/user-attachments/files/26722932/ImportMath-WeeklyReport.Sprint.3.-1.pdf)

* [cite_start]**[Technical Test Report - Sprint 3 (PDF)]
[ImportMath-Test Report(Sprint-3)-1.pdf](https://github.com/user-attachments/files/26722936/ImportMath-Test.Report.Sprint-3.-1.pdf)
**: Performance metrics for training latency and UI responsiveness. [cite: 4, 19, 94]

---
## 🚀 Sprint 4: Explainability & Ethics (Week 9)
[cite_start]*Focus: Implementing Step 6 (Explainability) and Step 7 (Ethics & Bias).* [cite: 110, 240]

* [cite_start]**[Weekly Progress Report - Sprint 4 (PDF)]
[ImportMath-WeeklyReport-Sprint4.pdf](https://github.com/user-attachments/files/26722941/ImportMath-WeeklyReport-Sprint4.pdf)
**: Team velocity, completed stories, and Sprint 5 planning. [cite: 120, 151, 182]
* [cite_start]**[Full Pipeline Test Report - Sprint 4 (PDF)]
[ImportMath-TestReport-Sprint4.pdf](https://github.com/user-attachments/files/26722958/ImportMath-TestReport-Sprint4.pdf)
**: End-to-end verification of Steps 1-7, bias detection accuracy, and clinical language audit. [cite: 147, 241, 246]
### 🏆 Sprint 5: User Testing & Final Polish (Week 10)
**Focus:** Usability testing with a non-CS participant, Docker optimization, and Lighthouse score perfection.
* 📄 **[Weekly Progress Report - Sprint 5 (PDF)]:
[ImportMath-WeeklyReport-Sprint5.pdf](https://github.com/user-attachments/files/27182777/ImportMath-WeeklyReport-Sprint5.pdf)
 Final burndown, Docker startup time (8s), and overall metrics.
* 📊 **[Usability Test Report (PDF)]: Participant profile, 7/7 task completion table, and SUS Score (85).
* 🎥 **[Usability Test Video (MP4)]: Screen recording of the participant completing Steps 1-7 independently.
* 📈 **[Lighthouse Audit Report (PDF)]: Official proof of 100 Performance, 100 Accessibility, 100 Best Practices, and 91 SEO scores.

#### 🛠️ Accessibility Fix Log (Sprint 5)
To achieve our perfect 100/100 Lighthouse Accessibility and Performance scores, the following optimizations were implemented during Sprint 5:
* **Resolved Render-Blocking Requests:** Added `&display=swap` and `preconnect` directives to Google Fonts in `index.html` to eliminate Largest Contentful Paint (LCP) delays.
* **Improved Color Contrast:** Adjusted text and background hex codes across the UI to strictly meet WCAG AA standards.
* **ARIA Labels & Alt Tags:** Ensured all UI interactive elements, icons, and buttons possess accessible names for screen readers.
---