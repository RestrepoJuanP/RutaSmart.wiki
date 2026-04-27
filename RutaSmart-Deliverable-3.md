# 1. Architecture & Data

## 1.1. Deployment Diagram

### Introduction

The deployment diagram for **RutaSmart** represents the physical distribution of the system across client devices, network infrastructure, application services, and external providers. The solution is composed of mobile/web clients used by drivers and guardians, an administrative web client, a centralized backend service, a relational database, and third-party services for maps and notifications. Communication between nodes occurs over **HTTPS** through the Internet. This deployment supports the main MVP functionalities, including user authentication, role-based access, student management, attendance confirmation, vehicle management, payment receipt registration, and financial/expense tracking.

### Architectural rationale

RutaSmart was defined as a platform with **client applications** for drivers, guardians, and administrators that communicate with a centralized backend API. The backend is responsible for business logic and persistence, and it integrates with external services for **maps** and **notifications**. The project documentation also states that a **payment gateway** may be incorporated in future iterations, but it is not part of the current MVP. 

The deployment view also reflects the functional scope already defined for the project. RutaSmart includes user registration and authentication, role-based access control, student management, daily attendance confirmation, route planning and visualization, manual payment registration, vehicle maintenance, and financial tracking.

### Current implementation basis

In the current integrated repository, RutaSmart is implemented as a **single Django web application** with modules for `accounts`, `students`, `conductor`, `vehiculo`, `finanzas`, and `pagos`. For development, the repository currently uses **SQLite** as local persistence. However, for the deployment diagram, the database is modeled as a **relational database server** to represent the intended deployment-oriented architecture more clearly. Planned external services such as maps and notifications are shown as architecture-level integrations aligned with the SRS, even if they are not fully implemented in the current MVP.

<img width="1434" height="762" alt="Deployment_Diagram_RutaSmart" src="https://github.com/user-attachments/assets/f8b90924-18e0-4ccc-b60a-e0dc2006d8c4" />

### Nodes included in the diagram

#### 1. `<<device>> Driver Mobile Device`

**Technologies:** Android 13+ / iOS 17+, mobile browser or PWA, GPS / Location Services.  
**Deployed artifact:** `RutaSmart Driver UI`.

This node represents the driver’s mobile access point to the system. It supports authentication, dashboard access, student management, vehicle management, financial records, and future route-related operations. The SRS identifies drivers as primary users and explicitly states that they require fast access to route information, simple administrative tools, and minimal interaction steps during operation. 

#### 2. `<<device>> Parent / Guardian Mobile Device`

**Technologies:** Android 13+ / iOS 17+, mobile browser or PWA.  
**Deployed artifact:** `RutaSmart Parent UI`.

This node represents access for guardians or parents. It supports authentication, attendance confirmation, payment receipt upload, payment tracking, and future notification features. The project documentation defines parents/guardians as secondary users who need quick interactions, reliable notifications, and transparent payment information. 

#### 3. `<<device>> Administrative Workstation`

**Technologies:** Windows / macOS / Linux, Chrome / Edge / Firefox.  
**Deployed artifact:** `RutaSmart Admin Web Panel`.

This node represents administrative access through a desktop or laptop browser. Its purpose is user supervision, record monitoring, and administrative configuration. The SRS explicitly includes an **Administrative Web Panel** as one of the user interfaces of the platform.

#### 4. `<<network>> Internet`

**Technologies:** HTTPS / TLS 1.2+.  
This node represents the communication medium that connects client devices, the backend, and external providers.

The documentation states that Internet connectivity is required for syncing attendance confirmations, calculating routes, delivering notifications, and updating records in real time. It also states that communication between client and backend must use secure protocols such as HTTPS. 

#### 5. `<<node>> Web / Application Server`

**Technologies:** Python 3.11+, Django 6.0.3 project structure, Django monolith with modules `accounts`, `students`, `conductor`, `vehiculo`, `finanzas`, and `pagos`.  
**Deployed artifacts:**
- `RutaSmart Web Application`
- `Authentication and Role Management Module`
- `Student Management Module`
- `Driver Support Module`
- `Vehicle Management Module`
- `Financial Tracking Module`
- `Guardian Payment Module`

This node centralizes the application logic. It handles authentication, role-based access, dashboard routing, business rules, file uploads, and persistence orchestration. This is consistent with the definition of a centralized backend API in the project perspective and with the integrated functional scope described in the SRS.

#### 6. `<<database server>> Relational Database Server`

**Technologies:** PostgreSQL 16 as deployment target / SQLite 3 in the current development repository.  
**Stored data:** users, roles, students, attendance confirmations, vehicles, maintenance records, payment records, expenses, and notifications.

The project documentation states that the backend persists operational data in a cloud database and must store user accounts, roles, student records, attendance confirmations, payment status, maintenance logs, and notifications.

#### 7. `<<external service>> Maps Provider`

**Technologies:** Google Maps Platform API or Mapbox API.  
**Purpose:** geocoding, route calculation, map visualization, navigation support.

This node is included because the project perspective explicitly states that RutaSmart depends on a **Maps API** for geocoding and route calculation/optimization support. It also aligns with the route planning and route visualization requirements in the SRS. 

#### 8. `<<external service>> Notification Provider`

**Technologies:** Firebase Cloud Messaging (FCM) or equivalent push notification provider.  
**Purpose:** reminders, alerts, and push notifications.

This node is justified because the project perspective explicitly includes a **Notification Service** and the functional requirements include parent notifications and operational alerts.

#### 9. `<<external service>> Payment Gateway` *(future)*

**Technologies:** Wompi / Mercado Pago / Stripe.  
**Purpose:** online payment processing.

This node must be marked as **future integration** because the project documentation states that a payment gateway may be incorporated in later versions and the user stories identify integrated electronic payment as **out of scope for the current MVP**. 

### Communication paths

The following communication paths should be represented in the UML Deployment Diagram:

- `Driver Mobile Device -> Internet -> Web / Application Server` using **HTTPS/REST**.
- `Parent / Guardian Mobile Device -> Internet -> Web / Application Server` using **HTTPS/REST**.
- `Administrative Workstation -> Internet -> Web / Application Server` using **HTTPS/REST**.
- `Web / Application Server <-> Relational Database Server` using **SQL**.
- `Web / Application Server -> Maps Provider` using **HTTPS API**.
- `Web / Application Server -> Notification Provider` using **Push API / HTTPS API**.
- `Web / Application Server -> Payment Gateway` using **HTTPS API**, explicitly marked as **future**.

These communication paths reflect the interfaces described in the project perspective and ensure that the diagram includes software, hardware, and network elements, as required by Deliverable 2.

### Suggested visual organization

To keep the diagram readable and aligned with UML deployment notation, the nodes should be arranged in three columns:

- **Left:** client devices (`Driver Mobile Device`, `Parent / Guardian Mobile Device`, `Administrative Workstation`).
- **Center:** infrastructure (`Internet`, `Web / Application Server`, `Relational Database Server`).
- **Right:** external services (`Maps Provider`, `Notification Provider`, `Payment Gateway`).

This organization highlights integration and makes it easier to explain the architecture during the deliverable presentation.

### Node technologies summary

- **Driver Mobile Device:** Android/iOS device, browser or PWA, GPS services.
- **Parent / Guardian Mobile Device:** Android/iOS device, browser or PWA.
- **Administrative Workstation:** desktop/laptop with browser access.
- **Web / Application Server:** Python 3.11+, Django 6.0.3 structure, integrated Django modules.
- **Relational Database Server:** PostgreSQL 16 (target deployment), SQLite 3 (current development persistence).
- **Maps Provider:** Google Maps Platform API or Mapbox API.
- **Notification Provider:** Firebase Cloud Messaging or equivalent push service.
- **Payment Gateway (future):** Wompi / Mercado Pago / Stripe.

### Conclusion

The proposed deployment diagram is consistent with the architecture defined in the first deliverable and with the scope of the current MVP. It shows how client devices, backend services, the database, and planned external integrations collaborate to support RutaSmart’s core capabilities. It also clearly distinguishes between elements already present in the integrated codebase and services that remain planned or future-oriented.

## 1.2. Component Diagram

## Overview

The following component diagram represents the architectural decomposition of the RutaSmart system into its main software modules and their dependency relationships. The diagram focuses on the implementation view of the system, highlighting how different components interact with each other and with external services.

The system is organized into logical packages, including client applications, core backend services, financial and operational management, communication services, and external integrations.

In this case, the system introduces an AI component to assist the driver, providing intelligent insights and helping them better understand and optimize their routes.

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

---
## Client Applications

### Driver Mobile App
Provides an interface for drivers to manage daily transportation operations. It allows drivers to create and manage students, confirm attendance, view and execute routes, register expenses and maintenance records, manage payments, and access financial summaries.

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

### Route Planning Component
Generates and manages transportation routes based on confirmed student attendance. It determines the sequence of stops and optimizes route execution.

### Boarding and Drop-off Component
Tracks the real-time status of student boarding and drop-off during route execution, ensuring operational visibility and control.

---

## Financial and Operational Management

### Payments Component
Handles the registration and tracking of payments made by parents for transportation services. It maintains payment history and supports financial calculations.

### Expense Tracking Component
Allows drivers to record operational expenses such as fuel, tolls, and other transportation-related costs.

### Maintenance Component
Manages vehicle maintenance records, including service history and maintenance alerts, ensuring proper vehicle operation.

### Financial Summary Component
Aggregates financial data by calculating total income, expenses, and balance over a specific period (e.g., monthly). It depends on both payments and expense data.

---

## Communication Services

### Notification Component
Responsible for sending notifications and alerts to users. It is triggered by events such as attendance changes, route updates, and maintenance alerts.

---

## External Integrations

### Maps API
Provides geolocation, routing, and navigation capabilities required by the route planning component.

### Notification Service
External service used to deliver push notifications to users in real time.

### Cloud Database
Centralized data storage system used by backend components to persist and retrieve application data.

### Payment Gateway (Optional)
External service intended for future integration to support online payment processing.

---

## Integration and Dependencies

The system follows a centralized architecture where client applications interact with backend components through defined dependencies. Backend components are interconnected based on functional requirements, and several of them rely on external services for full functionality.

Key integration aspects include:

- Route Planning Component depends on the Maps API for route generation.
- Notification Component depends on the Notification Service for message delivery.
- Financial Summary Component depends on both Payments and Expense Tracking components.
- Multiple backend components depend on the Cloud Database for data persistence.

This structure ensures modularity, scalability, and clear separation of responsibilities across the system.

## 1.3.Data Model

<img width="1404" height="874" alt="rutasmart_rds (2)" src="https://github.com/user-attachments/assets/6c6c36a3-a679-4779-b436-e73e398b52e5" />

 
## Overview
 
The schema consists of **9 tables** grouped into three domains: users & roles, fleet management, and billing.
 
---
 
## Tables
 
### Users & Roles
 
| Table | Primary Key | Description |
|-------|-------------|-------------|
| `Parent` | `id` | Stores student's parent account. Holds contact info including an emergency phone and home address. |
| `Driver` | `id` | Stores driver profiles with a unique identity document. |
| `School` | `school_id` | Represents schools with name, phone, and address. |
 
### Students
 
| Table | Primary Key | Foreign Keys | Description |
|-------|-------------|--------------|-------------|
| `Student` | `id` | `parent_id`, `school_id`, `driver_id` | Central entity of the schema. Each student is linked to one parent, one school, and one assigned driver. |
 
### Fleet
 
| Table | Primary Key | Foreign Keys | Description |
|-------|-------------|--------------|-------------|
| `Vehicle` | `placa` | `driver_id` | Represents a vehicle assigned to a driver. Stores brand, model, year, color, seats, fuel type, and transmission. |
| `Vehicle_maintenance` | `id` | `vehicle_id` | Logs maintenance events for a vehicle, including type, date, mileage, and an optional file attachment. |
| `Vehicle_document` | `id` | `vehicle_id` | Stores official vehicle documents (e.g. insurance, license). Tracks issue date, expiration date, and status. |
 
### Billing
 
| Table | Primary Key | Foreign Keys | Description |
|-------|-------------|--------------|-------------|
| `Bill` | `id` | `parent_id` | Represents a charge issued to a parent, with amount, issue date, and payment status. |
| `Payment_receipt` | `id` | `bill_id` | Records the proof of payment uploaded for a given bill, including the payment month and file attachments. |
 
---
 
## Relationships
 
| From | To | Cardinality | Notes |
|------|----|-------------|-------|
| `Parent` | `Student` | 1 to many | A parent can have multiple students. |
| `School` | `Student` | 1 to many | A school can have multiple students. |
| `Driver` | `Student` | 1 to many | A driver can be assigned to multiple students. |
| `Driver` | `Vehicle` | 1 to many | A driver can operate multiple vehicles. |
| `Vehicle` | `Vehicle_maintenance` | 1 to many | A vehicle can have multiple maintenance records. |
| `Vehicle` | `Vehicle_document` | 1 to many | A vehicle can have multiple associated documents. |
| `Parent` | `Bill` | 1 to many | A parent can have multiple bills issued. |
| `Bill` | `Payment_receipt` | 1 to 1 | Each bill has exactly one payment receipt associated with it. |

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
  <sub>Click the diagram to view it in full size.</sub>
</p>

## Slogan 

### - **Conecta rutas, personas y confianza**

## Color Palette
| Uso | Color | HEX |
|---|---|---|
| Azul marino principal | ![#06245c](https://placehold.co/72x18/06245c/06245c.png) | `#06245c` |
| Azul RutaSmart | ![#0b83f6](https://placehold.co/72x18/0b83f6/0b83f6.png) | `#0b83f6` |
| Azul cielo | ![#13a0ea](https://placehold.co/72x18/13a0ea/13a0ea.png) | `#13a0ea` |
| Verde bosque | ![#13653f](https://placehold.co/72x18/13653f/13653f.png) | `#13653f` |
| Verde Acento | ![#86e95b](https://placehold.co/72x18/86e95b/86e95b.png) | `86e95b` |
| Amarillo acento | ![#ffd95a](https://placehold.co/72x18/ffd95a/ffd95a.png) | `#ffd95a` |
| Rojo acento | ![#e5484d](https://placehold.co/72x18/e5484d/e5484d.png) | `#e5484d` |
| Texto oscuro | ![#021d49](https://placehold.co/72x18/021d49/021d49.png) | `#021d49` |
| Texto secundario | ![#6b7280](https://placehold.co/72x18/6b7280/6b7280.png) | `#6b7280` |
| Fondo claro | ![#f5f8fc](https://placehold.co/72x18/f5f8fc/f5f8fc.png) | `#f5f8fc` |

## Main Interface Screenshots

### Home Page
<img width="1919" height="711" alt="Captura de pantalla 2026-04-26 201506" src="https://github.com/user-attachments/assets/e45fe027-99bb-4fbd-b6b5-d424c067eecb" />
### Driver Dashboard
<img width="1795" height="836" alt="Captura de pantalla 2026-04-26 201558" src="https://github.com/user-attachments/assets/a76632e1-0579-4777-8be2-071037a40145" />

### Parent Dashboard
<img width="1919" height="676" alt="Captura de pantalla 2026-04-26 201635" src="https://github.com/user-attachments/assets/09c00f22-1d93-4ae1-a5f8-543de5a66616" />



# 3. Repository

The repository with the app code is located here: [Project code](https://github.com/RestrepoJuanP/RutaSmart)

# 4. Usability & User Experience Acceptance Test

## 4.1 System Information

* System Name: RutaSmart
* Version: MVP 1.0

## 4.2 General Objective of the Test

Validate that the user can create an account with a designated role and can access the respective functionalities of their role.

## 4.3 Scope of Evaluation

* Functionalities / Modules to Evaluate:

Create account with assigned role and login.
Correctly show dashboard according to the selected role.
Registration.
Viewing and editing of students.
Upload and approve payment receipt.
View payment receipt history.
Sehicle registration for drivers and student assignment.

* Out of Scope Functionalities:

Route creation.
Route recommendation using AI.

## 4.4 Input and Output Criteria

* Input Criteria:

For the modules to be evaluated, it is necessary to deploy the system and create their respective users with roles (Student/Driver).

* Output Criteria:

Created an account, logged in and are able to obtain visual results on the respective functionality of the role that you want to test.

## 4.5 User Profile Definition

* Type of User to Evaluate:

Students/Guardian.
Driver.

* Relevant User Characteristics:

Users without previous experience between 18-60 years old.

## 4.6 Success Metrics

The visualization of the functionalities is executed adequately in an estimated period of time.

## 4.7 Usability Indicators

Parent manages to upload a receipt by correctly selecting the student; Driver manages to assign students to a route in the desired order.
Average time to complete each critical task (account registration, upload receipt, approve/reject payment, create route, and assign stops), and number of clicks or steps required versus the optimal minimum.

## 4.8 Scales and Instruments

SUS (System Usability Scale) questionnaire with 10 items on a Likert scale 1–5, applied at the end of the testing session to obtain a global usability score.
Likert scale 1–5 on questions targeting visual clarity, ease of navigation, and confidence in completing flows.

## 4.9 Test Procedure Description

- Role Assignment: You will assume the role of parent/guardian or driver.
- Task execution: the participant must complete a list of tasks representative of their role, without receiving specific instructions on how to solve them.
- For the parent role: log in, register a student, upload a payment receipt associating it with your child, and consult your payment history.
- For the driver role: log in, review the receipt history and approve a pending one.
- Observe and write down the data obtained after conducting this process.
- Ask questions to the user after the test to see what they would like to see implemented on the app (post test interview).

## 4.10 Evaluator Role

The evaluator plays a strictly observer and non-intervening role. Its function is to record what happens during the test, not to guide the participant or correct their path, since the objective is to check if the application is intuitive on its own and if its interfaces allow the user to complete the tasks without external assistance.
The evaluator can: present the tasks that the user must perform, note errors and comments, answer questions about the statement of the task itself and intervene only if a technical blockage unrelated to the design occurs.

## 4.11 Instructions for the User

You will interact with RutaSmart, a web platform designed to manage school transportation centrally: it allows parents or guardians to register their children, upload payment receipts for the service and track them, and drivers to manage their vehicles and keep financial control of the payments received. In short, it seeks to replace WhatsApp groups, Excel spreadsheets and loose receipts with a single, orderly system.
During this session you will assume the role of [parent / driver] and we will ask you to perform some tasks to check the proper performance of the application.

---
 
## 4.12 Test Execution Results (Minimum Two Users)
 
### User 1
 
**Profile:** Systems Engineering student at Universidad EAFIT, between 18 and 25 years old, with an intermediate-to-advanced technical level and regular use of web applications.
 
**Tasks performed:**
- Conductor account creation
- Vehicle registration
- Navigation through the finance module
- Guardian account creation
- Payment receipt upload
**Metrics:**
- Task completion rate: ~85% (completed most tasks independently)
- Observed errors: 2 (minor confusion in the financial dashboard and payment module)
- Flow issues: 4 (vehicle form, address field, expense-vehicle relationship, home screen)
**Results per task:**
 
| Task | Result | Observation |
|------|--------|-------------|
| Conductor account registration | Successful | No issues encountered |
| Vehicle registration | Successful | Fields lacked descriptive hints, but task was completed |
| Finance module | Completed with difficulty | Confusion between dashboard expenses and specific receipts |
| Guardian account registration | Successful | No issues encountered |
| Payment receipt upload | Completed with observations | Payment should be linked to an existing debt |
 
**General observations:**
- Account creation for both roles was smooth and unblocked.
- Vehicle form fields lack sufficient guidance; placeholders or tooltips are recommended.
- The relationship between registered expenses and the corresponding vehicle is not visually clear.
- The home interface does not clearly guide the conductor toward next steps.
- The address field has no suggested format, leading to inconsistent entries.
---
 
### User 2
 
**Profile:** Systems Engineering student at Universidad EAFIT, between 18 and 25 years old, with an intermediate-to-advanced technical level and regular use of web applications.
 
**Tasks performed:**
- Account creation
- Electric vehicle registration
- Expense registration
- Payment receipt upload
- Student management
**Metrics:**
- Task completion rate: ~75% (completed main tasks with some interruptions due to unexpected validations)
- Critical errors found: 5 (incorrect amount saved, cylinder field shown for electric vehicle, receipt accepts any name, seats allow value 1, future dates not blocked)
- Flow issues: 4 ("line" field, address field, student list, conductor flow)
**Results per task:**
 
| Task | Result | Observation |
|------|--------|-------------|
| Account registration | Successful | No issues encountered |
| Electric vehicle registration | Completed with difficulty | "Line" field lacks example; cylinder field shown even when not applicable |
| Expense registration | Completed with error | Entered $25,000 but system saved $24,700 |
| Receipt upload | Completed with observations | Accepts any name without validation |
| Student management | Partially completed | Address field lacks format; list is not collapsible |
 
**General observations:**
- The user completed initial registration without difficulties, confirming that the authentication flow is solid.
- The "line" field for vehicles has no description or example, causing unnecessary confusion.
- The vehicle form does not apply conditional logic: selecting electric type still prompts for cylinder displacement.
- A calculation error was detected in the expense module: the saved value does not match the entered value.
- The payment receipt does not validate the holder's name, which represents a data integrity risk.
- The number of seats field allows a value of 1, which is not valid for school transportation.
- The system allows registering payments with future dates without any restriction.
---
 
## 4.13 Results Analysis
 
### Common issues across both users
 
- **Address field:** Neither user found a guided format for entering addresses, both in the conductor registration and student management modules.
- **Finance module:** Both users experienced difficulty navigating between general expenses and specific receipts.
- **Forms without context:** Fields such as "line" and "cylinder displacement" lack sufficient context for users to understand what is expected.
- **Payment module:** The absence of validations and the disconnect between payments and debts caused confusion in both cases.
### Performance differences
 
User 1 completed most tasks fluently, encountering difficulties mainly in understanding the financial module. User 2, when exploring more specific features such as the electric vehicle form and expense registration, encountered business logic errors that interrupted some tasks — though in no case was there a complete blocker.
 
### System strengths
 
- The registration and authentication flow is robust and clear across both roles.
- Vehicle creation works correctly for the standard case (conventional vehicle).
- Route visualization was identified as correct and useful by User 2.
- The authentication flow builds trust from the very first interaction.
- The overall module structure is understandable at a macro level.
### Critical pain points
 
- Calculation error in the expense module (discrepancy between entered and saved amount).
- Absent conditional logic in the vehicle form based on fuel type.
- Missing validations in payment receipts (holder name, future dates).
- Home screen and financial dashboard need stronger visual guidance for the user.
---
 
## 4.14 Conclusions and Improvement Opportunities
 
### Compliance with usability expectations
 
RutaSmart MVP successfully meets the core application flows. Both users were able to complete most of their tasks without external assistance, which indicates that the navigation architecture and registration flow are solid. The difficulties encountered were primarily related to missing validations, absent conditional logic in forms, and limited contextual guidance in certain fields — all of which are addressable in the next iteration.
 
### Prioritized improvements for the next iteration
 
| Priority | Improvement |
|----------|-------------|
| High | Fix the calculation error in the expense registration module |
| High | Add a guided format or input mask to the address field |
| High | Validate the holder's name in the payment receipt form |
| High | Implement conditional logic in the vehicle form (electric vehicles do not require cylinder displacement) |
| Medium | Add a tooltip or example to the vehicle "line" field |
| Medium | Link the payment module to the guardian's active debts |
| Medium | Redesign the conductor flow with a step-by-step guide |
| Medium | Set a valid minimum seat count (≥ 4) in the vehicle form |
| Low | Implement a collapsible student list in the conductor panel |
| Low | Block future dates in payment receipt registration |
 
# 5. Project Management

## 5.1. Backlog

Backlog for the project can be found here: [Project's Backlog](https://github.com/users/RestrepoJuanP/projects/2)

## 5.2. Weekly Meetings

## 5.3. Retrospective

# 6. Sprint Review

## Video: "AI implementation in the project and demo of its functionality"

[Project AI implementation demo video](https://youtu.be/FpZgjDETaAY)
