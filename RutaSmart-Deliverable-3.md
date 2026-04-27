# 1. Architecture & Data

## 1.1. Deployment Diagram

### Introduction

The deployment diagram for **RutaSmart** represents the physical distribution of the system across client devices, network infrastructure, application services, and external providers. The solution is composed of mobile/web clients used by drivers and guardians, an administrative web client, a centralized backend service, a relational database, and third-party services for maps and notifications. Communication between nodes occurs over **HTTPS** through the Internet. This deployment now also supports the MVP Sprint 3 functionalities, including route planning with map visualization, AI-powered route descriptions and recommendations (via OpenAI GPT-4o-mini and DALL-E 3), and embedding-based student-to-route matching.

### Changes made in Sprint 3

The following changes were made to the Deployment Diagram relative to the previous sprint:

- **Web / Application Server** — Two new Django application modules have been added to the backend:
  - `ruta`: manages route creation, stop assignment, and map-based visualization using the Google Maps API.
  - `ia`: integrates with the OpenAI API (GPT-4o-mini for natural language route descriptions, DALL-E 3 for route illustrations, and `text-embedding-3-small` for semantic route recommendations).
- **External Services** — A new `<<external service>> OpenAI API` node has been added to represent the AI inference services consumed by the `ia` module. This node was not present in the previous diagram.
- **Maps Provider** — This previously planned node is now actively consumed by the `ruta` module for stop geocoding and map-based route visualization.

### Architectural rationale

RutaSmart was defined as a platform with **client applications** for drivers, guardians, and administrators that communicate with a centralized backend API. The backend is responsible for business logic and persistence, and it integrates with external services for **maps**, **notifications**, and now **AI inference**. The project documentation also states that a **payment gateway** may be incorporated in future iterations, but it is not part of the current MVP.

### Current implementation basis

RutaSmart is implemented as a **single Django web application** with modules for `accounts`, `students`, `conductor`, `vehiculo`, `finanzas`, `pagos`, `ruta`, and `ia`. For development, the repository currently uses **SQLite** as local persistence. For the deployment diagram, the database is modeled as a **relational database server** to represent the intended deployment architecture. External services (Maps, OpenAI) are now actively used in Sprint 3.

<img width="1434" height="762" alt="Deployment_Diagram_RutaSmart" src="https://github.com/user-attachments/assets/f8b90924-18e0-4ccc-b60a-e0dc2006d8c4" />

> ⚠️ **Note:** The diagram image above should be updated to include the new `OpenAI API` external service node and the active connection from the `Web / Application Server` to the `Maps Provider`. Please regenerate the diagram in draw.io or GenMyModel with the changes described in this section.

### Nodes included in the diagram

#### 1. `<<device>> Driver Mobile Device`

**Technologies:** Android 13+ / iOS 17+, mobile browser or PWA, GPS / Location Services.  
**Deployed artifact:** `RutaSmart Driver UI`.

This node represents the driver's mobile access point. In Sprint 3, it now provides access to the Route Planning module and the AI Dashboard, where drivers can view AI-generated route descriptions, route illustrations, and route recommendations for students.

#### 2. `<<device>> Parent / Guardian Mobile Device`

**Technologies:** Android 13+ / iOS 17+, mobile browser or PWA.  
**Deployed artifact:** `RutaSmart Parent UI`.

This node represents access for guardians or parents, supporting authentication, attendance confirmation, payment receipt upload, and payment tracking.

#### 3. `<<device>> Administrative Workstation`

**Technologies:** Windows / macOS / Linux, Chrome / Edge / Firefox.  
**Deployed artifact:** `RutaSmart Admin Web Panel`.

This node represents administrative access through a desktop or laptop browser for user supervision and configuration.

#### 4. `<<network>> Internet`

**Technologies:** HTTPS / TLS 1.2+.  
This node represents the communication medium connecting client devices, the backend, and all external providers.

#### 5. `<<node>> Web / Application Server`

**Technologies:** Python 3.11+, Django 5.1+, modules: `accounts`, `students`, `conductor`, `vehiculo`, `finanzas`, `pagos`, `ruta`, `ia`.  
**Deployed artifacts:**
- `RutaSmart Web Application`
- `Authentication and Role Management Module`
- `Student Management Module`
- `Driver Support Module`
- `Vehicle Management Module`
- `Financial Tracking Module`
- `Guardian Payment Module`
- `Route Planning Module` *(new in Sprint 3)*
- `AI Route Intelligence Module` *(new in Sprint 3)*

#### 6. `<<database server>> Relational Database Server`

**Technologies:** PostgreSQL 16 (deployment target) / SQLite 3 (development).  
**Stored data:** users, roles, students, vehicles, maintenance records, payment records, expenses, routes, route stops, AI route metadata, and student embeddings.

#### 7. `<<external service>> Maps Provider`

**Technologies:** Google Maps Platform API or Mapbox API.  
**Purpose:** geocoding, route calculation, map visualization, navigation support.  
**Status:** actively integrated in Sprint 3 via the `ruta` module.

#### 8. `<<external service>> Notification Provider`

**Technologies:** Firebase Cloud Messaging (FCM) or equivalent.  
**Purpose:** reminders, alerts, and push notifications.  
**Status:** planned integration (not yet active in current MVP).

#### 9. `<<external service>> OpenAI API` *(new in Sprint 3)*

**Technologies:** OpenAI API — GPT-4o-mini (text generation), DALL-E 3 (image generation), `text-embedding-3-small` (semantic embeddings).  
**Purpose:** generate natural-language route descriptions, illustrative route images, and vector embeddings for intelligent route recommendations.  
**Status:** actively integrated in Sprint 3 via the `ia` module.

#### 10. `<<external service>> Payment Gateway` *(future)*

**Technologies:** Wompi / Mercado Pago / Stripe.  
**Purpose:** online payment processing.  
**Status:** planned for future iterations, not part of the current MVP.

### Communication paths

- `Driver Mobile Device → Internet → Web / Application Server` using **HTTPS/REST**
- `Parent / Guardian Mobile Device → Internet → Web / Application Server` using **HTTPS/REST**
- `Administrative Workstation → Internet → Web / Application Server` using **HTTPS/REST**
- `Web / Application Server ↔ Relational Database Server` using **SQL**
- `Web / Application Server → Maps Provider` using **HTTPS API** *(active)*
- `Web / Application Server → OpenAI API` using **HTTPS API** *(new in Sprint 3)*
- `Web / Application Server → Notification Provider` using **Push API / HTTPS API** *(planned)*
- `Web / Application Server → Payment Gateway` using **HTTPS API** *(future)*

---

## 1.2. Component Diagram

### Overview

The following component diagram represents the architectural decomposition of the RutaSmart system into its main software modules and their dependency relationships. The diagram focuses on the implementation view of the system, highlighting how different components interact with each other and with external services.

### Changes made in Sprint 3

The following changes were made to the Component Diagram relative to the previous sprint:

- **Route Planning Component** — Previously a planned component, it is now fully implemented. It includes sub-features: route creation, ordered stop assignment, and map-based visualization consuming the Maps API.
- **AI Route Intelligence Component** *(new)* — A completely new component has been added representing the `ia` Django module. It integrates with the OpenAI API for: (1) generating natural-language route descriptions using GPT-4o-mini, (2) generating illustrative route images using DALL-E 3, and (3) computing semantic embeddings using `text-embedding-3-small` to recommend compatible routes for a given student based on address similarity.
- **OpenAI API** *(new external integration)* — Added as a new external dependency consumed by the AI Route Intelligence Component.

<p align="center">
  <a href="https://github.com/user-attachments/assets/80e51177-1714-41ea-b37f-f914d33ad202">
    <img
      alt="RutaSmart Component Diagram"
      src="https://github.com/user-attachments/assets/80e51177-1714-41ea-b37f-f914d33ad202"
      width="100%" />
  </a>
</p>

<p align="center">
  <sub>Click the diagram to view it in full size.</sub>
</p>

> ⚠️ **Note:** The diagram image above should be updated to explicitly show the new **AI Route Intelligence Component** and its dependency on the **OpenAI API** external service. Please regenerate the diagram in draw.io or GenMyModel.

---

## Client Applications

### Driver Mobile App
Provides an interface for drivers to manage daily transportation operations. It allows drivers to create and manage students, confirm attendance, view and execute routes, register expenses and maintenance records, manage payments, access financial summaries, and — new in Sprint 3 — view AI-generated route insights and recommendations.

### Parent App / Portal
Allows parents to interact with the system by confirming student attendance, reviewing payment history, and receiving notifications related to transportation services.

### Administrative Web Panel
Provides administrative control over the system, including user management, role assignment, and system configuration.

---

## Core Backend Services

### Authentication Component
Handles user authentication processes such as login and registration. It is responsible for verifying user credentials and managing access control across the system.

### User and Role Management Component
Manages users and their associated roles (Driver, Parent, Admin). It controls permissions and ensures proper access to system functionalities.

### Student Management Component
Responsible for creating, updating, deactivating, and retrieving student information. This component is primarily used by drivers to manage their assigned students.

### Attendance Component
Manages daily attendance records for students. It allows attendance confirmation and provides data used by other modules such as route planning and notifications.

### Route Planning Component *(active in Sprint 3)*
Generates and manages transportation routes based on confirmed student attendance. It determines the sequence of stops, supports manual stop ordering, and renders an interactive map visualization using the Maps API.

### AI Route Intelligence Component *(new in Sprint 3)*
Integrates with the OpenAI API to enrich routes with artificial intelligence capabilities. Its responsibilities include: generating natural-language route descriptions (GPT-4o-mini), producing illustrative route images (DALL-E 3), computing address-based semantic embeddings, and recommending compatible existing routes for new students using cosine similarity between embeddings.

### Boarding and Drop-off Component
Tracks the real-time status of student boarding and drop-off during route execution, ensuring operational visibility and control.

---

## Financial and Operational Management

### Payments Component
Handles the registration and tracking of payments made by parents for transportation services. It maintains payment history and supports financial calculations.

### Expense Tracking Component
Allows drivers to record operational expenses such as fuel, tolls, and other transportation-related costs.

### Maintenance Component
Manages vehicle maintenance records, including service history and maintenance alerts.

### Financial Summary Component
Aggregates financial data by calculating total income, expenses, and balance over a specific period. It depends on both Payments and Expense Tracking components.

---

## Communication Services

### Notification Component
Responsible for sending notifications and alerts to users. It is triggered by events such as attendance changes, route updates, and maintenance alerts.

---

## External Integrations

### Maps API
Provides geolocation, routing, and navigation capabilities required by the Route Planning component. Actively integrated in Sprint 3.

### OpenAI API *(new in Sprint 3)*
Provides AI inference services: text generation (GPT-4o-mini), image generation (DALL-E 3), and embedding computation (`text-embedding-3-small`). Consumed exclusively by the AI Route Intelligence Component.

### Notification Service
External service used to deliver push notifications to users in real time.

### Cloud Database
Centralized data storage system used by all backend components to persist and retrieve application data.

### Payment Gateway *(future)*
External service intended for future integration to support online payment processing.

---

## Integration and Dependencies

Key integration aspects include:

- **Route Planning Component** depends on the **Maps API** for stop geocoding and map rendering.
- **AI Route Intelligence Component** depends on **OpenAI API** for text, image, and embedding generation.
- **AI Route Intelligence Component** depends on **Route Planning Component** (reads `Ruta` and `RutaParada` entities).
- **AI Route Intelligence Component** depends on **Student Management Component** (reads student address data for embedding generation).
- **Notification Component** depends on the **Notification Service** for message delivery.
- **Financial Summary Component** depends on both **Payments** and **Expense Tracking** components.
- All backend components depend on the **Cloud Database** for data persistence.

---

## 1.3. Data Model

<img width="1404" height="874" alt="rutasmart_rds" src="https://github.com/user-attachments/assets/6c6c36a3-a679-4779-b436-e73e398b52e5" />

> ⚠️ **Note:** The diagram image above corresponds to the Sprint 2 schema (9 tables). It must be updated to include the 4 new tables added in Sprint 3: `Ruta`, `RutaParada`, `RutaIA`, and `EstudianteEmbedding`. Please regenerate the diagram in GenMyModel.

### Changes made in Sprint 3

Four new tables were added to the relational data model to support route management and AI functionality:

| New Table | Module | Description |
|-----------|--------|-------------|
| `Ruta` | `ruta` | Represents a named route owned by a driver, with a target school address. |
| `RutaParada` | `ruta` | Represents an ordered stop in a route, linking a student to a specific route with a position index. |
| `RutaIA` | `ia` | Stores AI-generated content for a route: natural-language description, DALL-E image URL, and serialized embedding vector. |
| `EstudianteEmbedding` | `ia` | Stores the semantic embedding of a student's home address for route recommendation purposes. |

---

### Overview

The schema now consists of **13 tables** grouped into four domains: users & roles, students & fleet, billing, and route & AI intelligence.

---

### Tables

#### Users & Roles

| Table | Primary Key | Description |
|-------|-------------|-------------|
| `Parent` | `id` | Stores student's parent account with contact info including emergency phone and home address. |
| `Driver` | `id` | Stores driver profiles with a unique identity document. |
| `School` | `school_id` | Represents schools with name, phone, and address. |

#### Students

| Table | Primary Key | Foreign Keys | Description |
|-------|-------------|--------------|-------------|
| `Student` | `id` | `parent_id`, `school_id`, `driver_id` | Central entity. Each student is linked to one parent, one school, and one assigned driver. |

#### Fleet

| Table | Primary Key | Foreign Keys | Description |
|-------|-------------|--------------|-------------|
| `Vehicle` | `placa` | `driver_id` | Represents a vehicle assigned to a driver. Stores brand, model, year, color, seats, fuel type, and transmission. |
| `Vehicle_maintenance` | `id` | `vehicle_id` | Logs maintenance events for a vehicle. |
| `Vehicle_document` | `id` | `vehicle_id` | Stores official vehicle documents. Tracks issue date, expiration date, and status. |

#### Billing

| Table | Primary Key | Foreign Keys | Description |
|-------|-------------|--------------|-------------|
| `Bill` | `id` | `parent_id` | Represents a charge issued to a parent, with amount, issue date, and payment status. |
| `Payment_receipt` | `id` | `bill_id` | Records proof of payment uploaded for a given bill, including payment month and file attachments. |

#### Route & AI Intelligence *(new in Sprint 3)*

| Table | Primary Key | Foreign Keys | Description |
|-------|-------------|--------------|-------------|
| `Ruta` | `id` | `conductor_id` (→ User) | Represents a named school transportation route owned by a driver. Stores route name, school address, active status, and timestamps. |
| `RutaParada` | `id` | `ruta_id` (→ Ruta), `estudiante_id` (→ Student) | Represents an ordered stop within a route. Stores the position index (`orden`) of the student stop in the route sequence. |
| `RutaIA` | `id` | `ruta_id` (→ Ruta, OneToOne) | Stores AI-generated content for a route: natural-language description (GPT-4o-mini), illustration URL (DALL-E 3), and serialized embedding vector for semantic similarity. |
| `EstudianteEmbedding` | `id` | `estudiante_id` (→ Student, OneToOne) | Stores the semantic embedding of a student's home address, used by the route recommendation engine. |

---

### Relationships

| From | To | Cardinality | Notes |
|------|----|-------------|-------|
| `Parent` | `Student` | 1 to many | A parent can have multiple students. |
| `School` | `Student` | 1 to many | A school can have multiple students. |
| `Driver` | `Student` | 1 to many | A driver can be assigned to multiple students. |
| `Driver` | `Vehicle` | 1 to many | A driver can operate multiple vehicles. |
| `Vehicle` | `Vehicle_maintenance` | 1 to many | A vehicle can have multiple maintenance records. |
| `Vehicle` | `Vehicle_document` | 1 to many | A vehicle can have multiple associated documents. |
| `Parent` | `Bill` | 1 to many | A parent can have multiple bills issued. |
| `Bill` | `Payment_receipt` | 1 to 1 | Each bill has exactly one payment receipt associated. |
| `Driver (User)` | `Ruta` | 1 to many | A driver can own multiple named routes. *(new)* |
| `Ruta` | `RutaParada` | 1 to many | A route can have multiple ordered stops. *(new)* |
| `Student` | `RutaParada` | 1 to many | A student can appear in multiple routes as a stop. *(new)* |
| `Ruta` | `RutaIA` | 1 to 1 | Each route has at most one AI-generated data record. *(new)* |
| `Student` | `EstudianteEmbedding` | 1 to 1 | Each student has at most one address embedding record. *(new)* |

---

# 2. Corporate Image

<p align="center">
  <a href="https://github.com/user-attachments/assets/ba4722ab-63eb-489d-a0b2-a81f9d70da46">
    <img
      alt="Logo RutaSmart"
      src="https://github.com/user-attachments/assets/ba4722ab-63eb-489d-a0b2-a81f9d70da46"
      width="50%" />
  </a>
</p>
<p align="center">
  <sub>RutaSmart Logotype</sub>
</p>

## Slogan

> **"Connecting routes, people, and trust"**

## Color Palette

| Role | Color | HEX |
|------|-------|-----|
| Primary Navy Blue | ![#06245c](https://placehold.co/72x18/06245c/06245c.png) | `#06245c` |
| RutaSmart Blue | ![#0b83f6](https://placehold.co/72x18/0b83f6/0b83f6.png) | `#0b83f6` |
| Sky Blue | ![#13a0ea](https://placehold.co/72x18/13a0ea/13a0ea.png) | `#13a0ea` |
| Forest Green | ![#13653f](https://placehold.co/72x18/13653f/13653f.png) | `#13653f` |
| Accent Green | ![#86e95b](https://placehold.co/72x18/86e95b/86e95b.png) | `#86e95b` |
| Accent Yellow | ![#ffd95a](https://placehold.co/72x18/ffd95a/ffd95a.png) | `#ffd95a` |
| Accent Red | ![#e5484d](https://placehold.co/72x18/e5484d/e5484d.png) | `#e5484d` |
| Dark Text | ![#021d49](https://placehold.co/72x18/021d49/021d49.png) | `#021d49` |
| Secondary Text | ![#6b7280](https://placehold.co/72x18/6b7280/6b7280.png) | `#6b7280` |
| Light Background | ![#f5f8fc](https://placehold.co/72x18/f5f8fc/f5f8fc.png) | `#f5f8fc` |

## Main Interface Screenshots

The following screenshots demonstrate the brand identity elements (logo, color palette, and typography) integrated across the main interfaces of the application:

### Home Page
<img width="1919" height="711" alt="Home Page" src="https://github.com/user-attachments/assets/e45fe027-99bb-4fbd-b6b5-d424c067eecb" />

### Driver Dashboard
<img width="1795" height="836" alt="Driver Dashboard" src="https://github.com/user-attachments/assets/a76632e1-0579-4777-8be2-071037a40145" />

### Parent Dashboard
<img width="1919" height="676" alt="Parent Dashboard" src="https://github.com/user-attachments/assets/09c00f22-1d93-4ae1-a5f8-543de5a66616" />

---

# 3. Repository

The repository with the application code is located here: [RutaSmart on GitHub](https://github.com/RestrepoJuanP/RutaSmart)

## Requirements

All required libraries are listed in the `requirements.txt` file at the root of the repository:

```
Django>=5.1,<6.1
openai>=1.30.0
python-dotenv>=1.0.0
```

## Running the Application

### Prerequisites

- Python 3.11 or higher
- pip
- A virtual environment tool (`venv` recommended)

### Step-by-step instructions

**1. Clone the repository**

```bash
git clone https://github.com/RestrepoJuanP/RutaSmart.git
cd RutaSmart
```

**2. Create and activate a virtual environment**

On Linux / macOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

On Windows (PowerShell):
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file at the root of the project with the following variables:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

> The AI module (`ia`) requires a valid OpenAI API key to generate route descriptions, images, and embeddings.

**5. Apply database migrations**

```bash
python manage.py makemigrations
python manage.py migrate
```

**6. (Optional) Create a superuser for the admin panel**

```bash
python manage.py createsuperuser
```

**7. Run the development server**

```bash
python manage.py runserver
```

Open the application in your browser at: `http://127.0.0.1:8000/`

## Main Application Routes

| URL | Description |
|-----|-------------|
| `/` | Home page / authentication |
| `/admin/` | Django administration panel |
| `/students/` | Student management (driver role) |
| `/vehiculos/` | Vehicle management |
| `/finanzas/` | Financial dashboard and expense history |
| `/pagos/` | Payment receipt upload and tracking (guardian role) |
| `/ruta/` | Route planning and map visualization *(Sprint 3)* |
| `/ia/` | AI route insights and recommendations *(Sprint 3)* |

---

# 4. Usability & User Experience Acceptance Test

## 4.1 System Information

- **System Name:** RutaSmart
- **Version:** MVP v1.0

## 4.2 General Objective of the Test

Evaluate how effectively, efficiently, and satisfactorily users can interact with the RutaSmart MVP to complete key operational tasks, including account creation with role assignment, student registration, payment receipt management, and vehicle administration — without prior training or external guidance.

## 4.3 Scope of Evaluation

**Functionalities / Modules to Evaluate:**
- Account creation with assigned role (Driver / Guardian) and login
- Role-based dashboard display and navigation
- Student registration, viewing, and editing (Guardian role)
- Payment receipt upload and tracking (Guardian role)
- Receipt history review and approval (Driver role)
- Vehicle registration (Driver role)

**Out of Scope Functionalities:**
- Route creation and map visualization (evaluated separately)
- AI-powered route recommendations
- Notification system (not yet integrated)
- Administrative panel

## 4.4 Input and Output Criteria

**Input Criteria:**
- A deployed and accessible instance of the RutaSmart application
- Two test user accounts (one Driver, one Guardian) created prior to the session
- Standard web browser (Chrome or Firefox) on a desktop device
- Stable internet connection

**Output Criteria:**
- Successful task completion without external guidance
- Task completion time within acceptable thresholds (≤ 3 minutes per task)
- SUS score ≥ 68 (above industry average)
- Error rate ≤ 2 critical errors per session
- User satisfaction ≥ 3.5/5 on the Likert scale

## 4.5 User Profile Definition

**Type of User to Evaluate:**
- End-user: Guardian / Parent
- End-user: Driver / Fleet operator

**Relevant User Characteristics:**

| Characteristic | Value |
|---------------|-------|
| Age range | 18–60 years old |
| Technical skill level | Basic to intermediate |
| Experience with similar systems | None required |
| Context of use | Desktop browser, office/home environment |

## 4.6 Success Metrics

| Metric | Target |
|--------|--------|
| Task completion rate | ≥ 80% of tasks completed without assistance |
| Time on task | ≤ 3 minutes per individual task |
| Error rate | ≤ 2 critical errors per session |
| SUS score | ≥ 68 (industry benchmark for "Good" usability) |
| User satisfaction (Likert) | ≥ 3.5 / 5.0 average |

## 4.7 Usability Indicators

| Indicator | Description |
|-----------|-------------|
| **Learnability** | Can users complete core tasks without prior training? |
| **Efficiency** | How many steps and how much time are required per task? |
| **Error prevention and recovery** | Do form validations prevent invalid data entry? Can users recover from mistakes? |
| **Memorability** | Can users return to the system after a break and resume tasks without relearning? |
| **User satisfaction** | Do users feel confident and comfortable completing their tasks? |

## 4.8 Scales and Instruments

- **System Usability Scale (SUS):** 10 standardized items on a 5-point Likert scale, applied after the test session. Produces a global score from 0–100.
- **Task-specific Likert scale (1–5):** Applied per task to measure visual clarity, ease of navigation, and confidence.
- **Observation checklist:** Evaluator notes for errors, hesitations, and unexpected behaviors during the session.
- **Post-test interview:** Open-ended questions to capture qualitative feedback and improvement suggestions.

## 4.9 Test Procedure Description

1. **Introduction and briefing:** The evaluator introduces themselves, explains the purpose of the session (evaluating the application, not the user), and obtains verbal consent to proceed.
2. **Role assignment:** The participant is informed of the role they will assume (Guardian or Driver) and given login credentials.
3. **Task explanation:** The evaluator reads each task aloud. Tasks are presented one at a time. No hints on how to complete them are given.
4. **Task execution:** The participant performs the tasks independently. They are encouraged to "think aloud" to verbalize their reasoning.
5. **Observation and data collection:** The evaluator records task completion status, time on task, number of errors, and significant observations on the checklist.
6. **Post-test questionnaire:** The participant completes the SUS questionnaire and the task-specific Likert scale.
7. **Post-test interview:** The evaluator asks open-ended questions: *What did you find most confusing? What would you improve first? Did the system behave as you expected?*

## 4.10 Evaluator Role

The evaluator acts as a neutral observer throughout the session. Their responsibilities are:

- Present tasks clearly and without procedural guidance
- Observe and document user behavior, hesitations, and errors
- Record time on task using a stopwatch
- Note any unexpected interactions or UI confusion
- Ask clarifying questions only after a task is complete
- Avoid influencing user decisions during task execution
- Intervene only if a technical error (unrelated to design) blocks the session

## 4.11 Instructions for the User

*"You will interact with RutaSmart, a web platform designed to centralize school transportation management. It allows parents and guardians to register their children, upload payment receipts, and track payment history. Drivers can manage their vehicles, review payment receipts from guardians, and monitor their financial activity.*

*During this session, you will assume the role of [Parent / Driver] and we will ask you to perform a series of tasks to evaluate the application.*

*Please interact with the system as naturally as you would in a real scenario. Think aloud while you navigate — tell us what you are thinking, what you expect to happen, and what confuses you. There are no right or wrong answers. We are evaluating the application, not you."*

---

## 4.12 Test Execution Results (Minimum Two Users)

### User 1

**Profile description:**  
Systems Engineering student at Universidad EAFIT, between 18 and 25 years old, with intermediate-to-advanced technical proficiency and regular experience with web applications.

**Tasks performed:**
- Driver account creation
- Vehicle registration
- Navigation through the finance module
- Guardian account creation
- Payment receipt upload

**Metrics collected:**

| Metric | Value |
|--------|-------|
| Task completion rate | ~85% |
| Observed errors | 2 (minor) |
| Flow issues identified | 4 |
| Estimated time per session | ~18 minutes |

**Results per task:**

| Task | Result | Observation |
|------|--------|-------------|
| Driver account registration | ✅ Successful | No issues encountered |
| Vehicle registration | ✅ Successful | Fields lacked descriptive hints, but task was completed |
| Finance module navigation | ⚠️ Completed with difficulty | Confusion between dashboard expenses and specific receipts |
| Guardian account registration | ✅ Successful | No issues encountered |
| Payment receipt upload | ⚠️ Completed with observations | Payment should be linked to an existing debt |

**Usability scores:**
- Task satisfaction (Likert average): **3.6 / 5.0**
- SUS score: **71 / 100** (above industry average — "Good")

**Observations and issues encountered:**
- Account creation for both roles was smooth and unblocked.
- Vehicle form fields lack sufficient guidance; placeholders or tooltips are recommended.
- The relationship between registered expenses and the corresponding vehicle is not visually clear.
- The home interface does not clearly guide the driver toward next steps after login.
- The address field has no suggested format, leading to inconsistent entries.

---

### User 2

**Profile description:**  
Systems Engineering student at Universidad EAFIT, between 18 and 25 years old, with intermediate-to-advanced technical proficiency and regular experience with web applications.

**Tasks performed:**
- Account creation
- Electric vehicle registration
- Expense registration
- Payment receipt upload
- Student management

**Metrics collected:**

| Metric | Value |
|--------|-------|
| Task completion rate | ~75% |
| Critical errors found | 5 |
| Flow issues identified | 4 |
| Estimated time per session | ~22 minutes |

**Results per task:**

| Task | Result | Observation |
|------|--------|-------------|
| Account registration | ✅ Successful | No issues encountered |
| Electric vehicle registration | ⚠️ Completed with difficulty | "Line" field lacks example; cylinder field shown even for electric vehicles |
| Expense registration | ❌ Completed with error | Entered $25,000 but system saved $24,700 |
| Receipt upload | ⚠️ Completed with observations | Accepts any name without validation |
| Student management | ⚠️ Partially completed | Address field lacks format guidance; list is not collapsible |

**Usability scores:**
- Task satisfaction (Likert average): **3.2 / 5.0**
- SUS score: **63 / 100** (below industry average — "OK", but needs improvement)

**Observations and issues encountered:**
- The user completed initial registration without difficulties, confirming that the authentication flow is solid.
- The "line" field for vehicles has no description or example, causing unnecessary confusion.
- The vehicle form does not apply conditional logic: selecting electric fuel type still prompts for cylinder displacement.
- A calculation error was detected in the expense module: the saved value does not match the entered amount.
- The payment receipt does not validate the holder's name, representing a data integrity risk.
- The number of seats field allows a value of 1, which is not valid for school transportation.
- The system allows registering payments with future dates without any restriction.

---

## 4.13 Results Analysis

### Common usability issues across both users

| Issue | Module | Severity |
|-------|--------|----------|
| Address field has no guided format | Student Management / Registration | High |
| Finance module navigation is confusing | Finanzas Dashboard | High |
| Vehicle form fields lack context or placeholders | Vehicle Registration | Medium |
| Payment module disconnected from existing debts | Pagos | Medium |

### Differences in performance

User 1 completed most tasks fluently, encountering difficulties mainly in understanding the financial module. User 2, when exploring more specific features such as the electric vehicle form and expense registration, encountered business logic errors that interrupted some tasks — though in no case was there a complete blocker. User 2's lower SUS score (63 vs. 71) reflects a greater number of encountered errors and a higher sensitivity to missing validations.

### System strengths

- The registration and authentication flow is robust and intuitive across both roles.
- Vehicle creation works correctly for the standard case (conventional vehicle).
- The overall module structure is understandable at a macro level.
- The authentication flow builds trust from the first interaction.

### Critical pain points

- Calculation error in the expense module (discrepancy between entered and saved amount)
- Absent conditional logic in the vehicle form based on fuel type
- Missing validations in payment receipts (holder name, future dates, minimum seat count)
- Home screen and financial dashboard require stronger visual guidance

---

## 4.14 Conclusions and Improvement Opportunities

### Whether the system meets usability expectations

RutaSmart MVP successfully supports the core application flows. Both users were able to complete most tasks without external assistance, confirming that the navigation architecture and registration flow are solid. The combined SUS average of **67 / 100** falls just at the industry benchmark for acceptable usability. The critical errors encountered — specifically the expense calculation bug and absent form validations — are the primary factors preventing a higher score.

### Prioritized recommendations for future iterations

| Priority | Improvement |
|----------|-------------|
| 🔴 High | Fix the calculation error in the expense registration module |
| 🔴 High | Add a guided format or input mask to the address field |
| 🔴 High | Implement conditional logic in the vehicle form (electric vehicles → hide cylinder field) |
| 🔴 High | Validate the holder's name in the payment receipt form |
| 🟡 Medium | Link the payment module to the guardian's active debts |
| 🟡 Medium | Add tooltips or examples to ambiguous vehicle fields ("line", "cylinder displacement") |
| 🟡 Medium | Redesign the driver home screen with a step-by-step onboarding guide |
| 🟡 Medium | Set a valid minimum seat count (≥ 4) in the vehicle registration form |
| 🟢 Low | Block future dates in payment receipt registration |
| 🟢 Low | Implement a collapsible student list in the driver panel |

---

# 5. Project Management

## 5.1. Backlog

The full project backlog with updated statuses, tasks, and responsible team members is tracked on the GitHub Project Board:  
📋 [Project Backlog](https://github.com/users/RestrepoJuanP/projects/2)

The following table summarizes the user stories addressed in Sprint 3:

| ID | User Story | Status | Responsible |
|----|-----------|--------|-------------|
| US-11 | As a driver, I want to create a named route and assign a school address, so I can organize my daily trips. | ✅ Done | Miguel Ángel Ortiz |
| US-12 | As a driver, I want to assign students to a route in a specific order, so the stops reflect the pickup sequence. | ✅ Done | Miguel Ángel Ortiz |
| US-13 | As a driver, I want to visualize my route on a map with all assigned stops, so I can navigate efficiently. | ✅ Done | Miguel Ángel Ortiz |
| US-14 | As a driver, I want the system to generate an AI-powered description of my route, so I can communicate it clearly to parents. | ✅ Done | Tomás Sepúlveda |
| US-15 | As a driver, I want to see an AI-generated illustration of my route, so I can identify it quickly at a glance. | ✅ Done | Tomás Sepúlveda |
| US-16 | As a driver, I want the system to recommend compatible existing routes for a new student based on their address, so I can assign them efficiently. | ✅ Done | Juan Pablo Restrepo |
| US-17 | As a driver, I want to view a dashboard with all AI-enriched routes and their recommendation scores, so I can manage my fleet intelligently. | ✅ Done | Juan Pablo Restrepo |

**Acceptance Criteria (example — US-11):**

> **Given** a logged-in driver is on the route creation page,  
> **When** they enter a valid route name and school address and submit the form,  
> **Then** the system shall create a new route linked to the driver's account and display it in the route list.

> **Given** a driver submits the form with missing required fields,  
> **When** the server processes the request,  
> **Then** the system shall return validation errors and not create the route.

---

## 5.2. Weekly Meetings

Weekly meetings are conducted to ensure alignment, task distribution, and progress tracking. Each team member answers:

1. What did I do last week?
2. What will I do this week?
3. Are there any obstacles?

---

### Week 1 — Sprint 3 Planning

**Tomás Sepúlveda**
- *Last week:* Participated in Sprint 2 review and retrospective.
- *This week:* Will start designing the AI module structure and reviewing OpenAI API documentation.
- *Obstacles:* None.

**Juan Pablo Restrepo**
- *Last week:* Completed final integration tests for the accounts module in Sprint 2.
- *This week:* Will help plan the route module data model alongside Miguel.
- *Obstacles:* None.

**Julián Jiménez**
- *Last week:* Delivered the guardian payment and receipt modules in Sprint 2.
- *This week:* Will work on usability improvements identified in the Sprint 2 review.
- *Obstacles:* None.

**Miguel Ángel Ortiz**
- *Last week:* Worked on initial Maps API connection.
- *This week:* Will formalize the `Ruta` and `RutaParada` models and create the route creation form.
- *Obstacles:* Need to confirm which Maps API key to use.

**Samuel Herrera**
- *Last week:* Delivered the student management module in Sprint 2.
- *This week:* Will support the definition of acceptance criteria for Sprint 3 user stories.
- *Obstacles:* None.

---

### Week 2 — Route Module Development

**Tomás Sepúlveda**
- *Last week:* Studied OpenAI API structure and created the `ia` Django app skeleton with models.
- *This week:* Will implement `generar_descripcion_ruta` using GPT-4o-mini.
- *Obstacles:* None.

**Juan Pablo Restrepo**
- *Last week:* Defined the data model for `Ruta` and `RutaParada` and created migrations.
- *This week:* Will work on the AI recommendation service using embeddings and cosine similarity.
- *Obstacles:* None.

**Julián Jiménez**
- *Last week:* Reviewed usability issues from Sprint 2 testing.
- *This week:* Will apply fixes to form validations and financial dashboard navigation.
- *Obstacles:* None.

**Miguel Ángel Ortiz**
- *Last week:* Implemented route creation form and student stop assignment view.
- *This week:* Will integrate the Google Maps API and implement the map visualization view.
- *Obstacles:* Maps API key configuration needs to be shared securely with the team.

**Samuel Herrera**
- *Last week:* Helped document acceptance criteria for Sprint 3 stories.
- *This week:* Will support testing of the route assignment flow.
- *Obstacles:* None.

---

### Week 3 — AI Integration and Testing

**Tomás Sepúlveda**
- *Last week:* Completed GPT-4o-mini route description generation and DALL-E 3 image generation.
- *This week:* Will implement the AI dashboard template and route detail view.
- *Obstacles:* DALL-E image URLs expire; need to evaluate caching strategy.

**Juan Pablo Restrepo**
- *Last week:* Implemented embedding generation (`text-embedding-3-small`) and cosine similarity function.
- *This week:* Will finalize the route recommendation view and integrate it with the AI dashboard.
- *Obstacles:* None.

**Julián Jiménez**
- *Last week:* Fixed expense calculation error and improved financial module navigation.
- *This week:* Will run internal testing on all financial and payment flows.
- *Obstacles:* None.

**Miguel Ángel Ortiz**
- *Last week:* Completed the map visualization view with stop markers.
- *This week:* Will run integration tests for the full route flow (create → assign students → view map).
- *Obstacles:* None.

**Samuel Herrera**
- *Last week:* Tested route assignment form and identified edge cases with empty student lists.
- *This week:* Will support the design and execution of the usability acceptance test.
- *Obstacles:* Need to recruit at least two external test users.

---

### Week 4 — Usability Testing and Documentation

**Tomás Sepúlveda**
- *Last week:* Finalized the AI dashboard and integrated all three OpenAI services (text, image, embedding) end-to-end.
- *This week:* Will run the usability test with assigned users and document results.
- *Obstacles:* None.

**Juan Pablo Restrepo**
- *Last week:* Completed and tested the route recommendation engine.
- *This week:* Will update the README with Sprint 3 instructions and new routes.
- *Obstacles:* None.

**Julián Jiménez**
- *Last week:* Tested all financial and payment modules after validation fixes.
- *This week:* Will contribute to the project wiki documentation for Deliverable 3.
- *Obstacles:* None.

**Miguel Ángel Ortiz**
- *Last week:* Ran full integration tests on the route module.
- *This week:* Will update the deployment and component diagrams to reflect Sprint 3 changes.
- *Obstacles:* None.

**Samuel Herrera**
- *Last week:* Conducted usability tests and collected results from two users.
- *This week:* Will analyze and document the usability test results for the deliverable.
- *Obstacles:* None.

---

### Week 5 — Final Review and Sprint Delivery

**Tomás Sepúlveda**
- *Last week:* Completed AI module and supported wiki documentation.
- *This week:* Will prepare the sprint pitch for the Sprint Review presentation.
- *Obstacles:* None.

**Juan Pablo Restrepo**
- *Last week:* Updated README and confirmed all modules run correctly on a clean environment.
- *This week:* Will do a final review of the deliverable wiki page and submit.
- *Obstacles:* None.

**Julián Jiménez**
- *Last week:* Finalized financial module fixes and documentation.
- *This week:* Will participate in the Sprint Retrospective and review meeting.
- *Obstacles:* None.

**Miguel Ángel Ortiz**
- *Last week:* Updated architecture diagrams.
- *This week:* Will prepare the demo of the route and AI modules for the Sprint Review.
- *Obstacles:* None.

**Samuel Herrera**
- *Last week:* Finalized usability test analysis and improvement recommendations.
- *This week:* Will support the sprint demo and participate in the retrospective.
- *Obstacles:* None.

---

## 5.3. Retrospective

The team conducted a Sprint Retrospective after the Sprint 3 Review.

### ✅ What should we continue doing? *(Best practices)*

- Using GitHub Issues for clear task tracking and traceability.
- Defining acceptance criteria before beginning implementation of any user story.
- Maintaining version control discipline with descriptive commit messages per team member.
- Conducting structured weekly standups where every member reports status and blockers.
- Working modularly (one developer per application module) to reduce merge conflicts.

### 🚀 What should we start doing? *(Process improvements)*

- Running integration tests earlier in the sprint, not just at the end, to catch conflicts between modules before they accumulate.
- Writing form validation logic as part of the initial implementation, not as a post-testing fix.
- Documenting environment variable requirements (like API keys) in the README from the beginning of the sprint.
- Performing brief mid-sprint demos (informal) to detect UI/UX problems before the formal acceptance test.

### 🛑 What should we stop doing? *(Process problems and bottlenecks)*

- Leaving usability validation for the last sprint week — this compresses the time available to fix identified issues.
- Skipping conditional UI logic (e.g., electric vehicle form showing cylinder field) in the first implementation pass.
- Accumulating documentation debt by updating the wiki only at deliverable time.
- Advancing individual tasks without notifying the team of interface or model changes that affect other modules.

---

# 6. Sprint Review

## Pitch Summary

RutaSmart's third sprint delivered two major capabilities: a fully functional **Route Planning module** and an **AI Route Intelligence module**. Drivers can now create named routes, assign students as ordered stops, and visualize the complete route on an interactive map. Beyond logistics, the system introduces an AI layer powered by OpenAI: each route receives a natural-language description (GPT-4o-mini), an illustrative image (DALL-E 3), and a semantic embedding. This embedding enables the platform to automatically recommend the most geographically compatible existing route for a new student, based on cosine similarity between address vectors. Together, these features transform RutaSmart from a manual record system into an intelligent, proactive transportation management platform.

## Video Demo

📽️ [Sprint 3 Demo — AI Implementation and Route Planning](https://youtu.be/FpZgjDETaAY)

## Functionalities Demonstrated

| Feature | Module | Demonstrated by |
|---------|--------|----------------|
| Route creation and student stop assignment | `ruta` | Miguel Ángel Ortiz |
| Map-based route visualization | `ruta` | Miguel Ángel Ortiz |
| AI route description generation (GPT-4o-mini) | `ia` | Tomás Sepúlveda |
| AI route image generation (DALL-E 3) | `ia` | Tomás Sepúlveda |
| Student-to-route recommendation via embeddings | `ia` | Juan Pablo Restrepo |
| AI dashboard and route recommendations view | `ia` | Juan Pablo Restrepo |
