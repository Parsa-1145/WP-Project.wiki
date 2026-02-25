## Responsibilities and Tasks

To ensure a smooth and organized development process, our team divided the tasks based on specific system modules and application features.

### Backend & Infrastructure
* **Core Setup & DevOps ([Ali Almasi](https://github.com/AliAlmasiZ)):** Configured the main Django settings, database connections, and handled the complete Dockerization of the project using `Dockerfile` and `docker-compose.yml`.
* **Accounts & Authentication App ([Parsa Zamiri](https://github.com/Parsa-1145)):** Developed the custom `User` model, implemented Role-Based Access Control (RBAC), and wrote custom validators for Iranian National IDs and phone numbers.
* **Cases App ([Parsa Zamiri](https://github.com/Parsa-1145)):** Designed and implemented the REST APIs and models for `Case`, `Complaint`, and `CrimeScene`, including complex state transitions (e.g., OPEN_INVESTIGATION to TRIAL).
* **Evidence App ([Ali Almasi](https://github.com/AliAlmasiZ)):** Built the polymorphic evidence system supporting `WitnessEvidence`, `BioEvidence` (with multiple images), `VehicleEvidence`, and `IdentityEvidence`.
* **Submissions App ([Parsa Zamiri](https://github.com/Parsa-1145)):** Created the buffer and hierarchical approval workflow system for actions requiring supervisor or admin consent.
* **Investigation App ([Parsa Zamiri](https://github.com/Parsa-1145)):** Implemented the logic for linking suspects to cases, recording supervisor/detective scores, and guilt assessments.
* **Payments App ([Ali Almasi](https://github.com/AliAlmasiZ)):** Handled the payment processing logic and gateway integration.

### Frontend & UI/UX
* **Core Architecture & Routing ([Parsa Pordeli](https://github.com/ymmcake)):** Set up the Vite + React environment, configured `react-router-dom` for client-side navigation, and established global session management.
* **Authentication Flow ([Parsa Pordeli](https://github.com/ymmcake)):** Developed the login interfaces and protected private routes based on the authenticated user's role.
* **Cases & Crime Scene Dashboard ([Parsa Pordeli](https://github.com/ymmcake)):** Built the UI for listing, filtering, and viewing detailed case files and crime scene reports.
* **Evidence Management UI ([Parsa Pordeli](https://github.com/ymmcake)):** Created the dynamic interfaces for uploading media and recording details for different evidence types.
* **Detective Board ([Parsa Pordeli](https://github.com/ymmcake)):** Developed the interactive investigation board, utilizing `html2canvas` for exporting the board state.
* **Reusable Forms & API Integration ([Parsa Pordeli](https://github.com/ymmcake)):** Designed modular form components using Tailwind CSS and connected them to the backend APIs using `axios`.
* **Submissions Review Panel ([Parsa Pordeli](https://github.com/ymmcake)):** Implemented the interface for higher-ranking officers to review, approve, or reject pending system actions.

---

## Development Conventions

### Naming Conventions
* **Backend (Python & Django):** * Followed **PEP 8** standards.
  * `snake_case` for variables, functions, and database fields (e.g., `crime_datetime`, `lead_detective`, `plate_number`).
  * `PascalCase` for Classes and Models (e.g., `WitnessEvidence`, `CrimeScene`, `CaseSuspectLink`).
* **Frontend (React & JavaScript):**
  * `camelCase` for standard variables, hooks, and helper functions (e.g., `handleLogin`, `isVerified`).
  * `PascalCase` for React Components and their corresponding file names (e.g., `DetectiveBoard.jsx`, `CaseCard.jsx`).


### Commit Message Conventions
* Followed a consistent commit message format: `<Backend|Frontend>: (component)? - message`
    * Example: `Backend: case - changes suggested suspect details schema`
    * Example: `Frontend: submission - clean up submission form`

### Branching Strategy
To maintain a fast-paced development cycle and avoid complex merge conflicts, our team adopted a **Trunk-Based Development** approach.






