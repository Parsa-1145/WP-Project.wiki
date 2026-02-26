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

## Project Management and Task Allocation
* We Divided the system requirements into **Backend** and **Frontend**. Within each part, we grouped requirements into main features such as Authentication, Case Management, Evidence Handling, etc.
* Each requirements was assigned to a specific team member. We also discussed our progress and ensure smooth integration.


## Key System Entities and Architectural Decisions
* **`User`:** 
  * *Why we need it:* The default Django user model is too basic for this domain. We extended `AbstractUser` to track real-world police attributes like a strict `national_id` and, most importantly, the physical `status` of a person in the system (e.g., `WANTED`, `ARRESTED`, `RELEASED_ON_BAIL`, `FREE`).

* **`Case`:**
  * *Why we need it:* This is the heart of the application. Everything revolves around a case. We designed it to act as a central hub that links the assigned lead detective, the supervisor, the suspects, and the complainants together. It also strictly tracks the `crime_level` (from Level 1 to Critical) and the current phase of the investigation (e.g., `INTEROGATING_SUSPECTS`, `GUILT_ASSESMENT`, or `TRIAL`).

* **`Evidence` (Polymorphic Design):**
  * *Why we need it:* Evidence isn't just one generic thing. A biological sample needs a coroner's report (`BioEvidence`), while a getaway car needs specific fields like color, license plate, or VIN (`VehicleEvidence`). Instead of making one giant, messy table with dozens of empty columns, we created a parent `Evidence` model and specific child models. This kept our database clean and allowed us to write custom validation logic (like ensuring a vehicle doesn't incorrectly have both a plate and a serial number simultaneously).

* **`Submission`:**
  * *Why we need it:* The project requirements demanded strict hierarchical approvals (RBAC). A regular officer can't just close a case or randomly add a suspect without oversight. The `Submission` model acts as a "waiting room" or buffer. When a user tries to perform a restricted action, a `Submission` is created and waits for a higher-ranking officer to approve or reject it. This design ensures accountability and traceability for all critical actions in the system.
  
* **`Complaint` & `CrimeScene`:**
  * *Why we need it:* In reality, a citizen's complaint or a reported crime scene isn't automatically considered a full "Case" right away. We kept these entities separate from the `Case` model so they can be processed, reviewed, and approved independently before a formal investigation is opened.


## NPM Packages
* **`axios`**: We used this as our HTTP client to make API requests from the React frontend to our Django backend, making it easy to handle data and authentication tokens.
* **`tailwindcss`**: We used this for our styling.
* **`html2canvas`**: This was specifically used in the Detective Board. It allows users to capture and download a "screenshot" of their investigation board.
* **`lucide-react`**: Provided a clean and consistent set of icons for our buttons, menus, and dashboards.
* **`react-router-dom`**: Handled our client-side routing, letting users navigate smoothly between different views (like Cases, Evidence, and Submissions) without reloading the browser.








