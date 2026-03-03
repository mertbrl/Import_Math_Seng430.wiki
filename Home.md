#  System Architecture
## Overview
HEALTH-AI is built with a layered backend architecture and a component-based frontend design to ensure modularity, scalability, and a seamless 7-step educational experience. The system is optimized to deliver a clinical machine learning journey within a target 45-minute timeframe.

## Project Team
* Zeynep Nur KARABAY (202127011): Product Owner.

* Mert BURSALIOĞLU (202227004): Scrum Master & Lead Developer.

* Yusuf ALİ MERTYÜREK (202127002): Developer & UX Designer.

* Çiğdem TAPKAN (202127401): QA / Documentation Lead.

### Backend Layers
The backend is developed using FastAPI and follows SOLID principles to maintain a clean separation of concerns:

* API Layer: Defines the /api/v1 prefix and handles all incoming HTTP requests and response formatting.

* Service Layer: Acts as the bridge between the API and ML logic, managing business rules and session-based data handling.

* ML Core Layer: A specialized module for Scikit-learn integrations, responsible for data preprocessing (SMOTE, Normalization) and model training/evaluation.

### Frontend Design

The user interface is powered by React 18 and Vite, utilizing a component-based architecture tailored for high-performance visualization.
* Feature-Based Structure: UI components are organized by the 7 educational steps (e.g., features/context, features/ethics).

* Mathematical Depth: Integrated tools for overfitting control and detailed data distribution visualizations.

* UX Standards: Designed to reach a Lighthouse accessibility score of $\ge$ 80 with a "Green Theme" medical aesthetic.

### Execution Flow
The platform follows a strictly defined data flow to ensure independent execution of complex ML tasks:

* User Interaction → Frontend Step → API → Service → ML Engine → JSON Response.

* Independent Services: Explainability (XAI), fairness audits, and certificate generation are triggered as independent services after model evaluation is complete.

* Asynchronous Processing: Model training is handled asynchronously to prevent UI freezing, returning a task_id for status polling.

### Technical Constraints
* File Size: A strict system limit of 50 MB for custom CSV uploads.

* State Management: Current state is stored in-memory for fast session handling during the educational simulation.

* Quality Gate: Every feature undergoes QA validation before merging to ensure code integrity