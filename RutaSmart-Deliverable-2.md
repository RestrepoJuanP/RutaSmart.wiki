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

<p align="center">
  <a href="https://github.com/user-attachments/assets/7b47de83-7173-4aad-a826-93f2a484cabe">
    <img
      alt="RutaSmart Component Diagram"
      src="https://github.com/user-attachments/assets/7b47de83-7173-4aad-a826-93f2a484cabe"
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

# 1.3. Relational Database Diagram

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

# 2. Mockups

<p align="center">
  <img width="900" alt="Login Screen" src="https://github.com/user-attachments/assets/c7a464e6-adc2-4002-acb5-e417643d5b69" />
</p>

**Login Screen**  
This screen allows users to sign in with their email and password. After validation, the system redirects them to the dashboard based on their role. It also provides a link for new users to register.

<p align="center">
  <img width="900" alt="Driver Dashboard" src="https://github.com/user-attachments/assets/d64bb99d-08fb-4411-9e52-32fb65948a6f" />
</p>

**Driver Dashboard**  
This dashboard is the main entry point for drivers. It provides quick access to vehicle management and finance features, including vehicle registration, vehicle listing, payment receipts, and expense control.

<p align="center">
  <img width="900" alt="Vehicle List" src="https://github.com/user-attachments/assets/d60fa1a2-b5dc-4c74-9259-ab0f71b0d7ac" />
</p>

**Vehicle List**  
This screen shows the vehicles linked to the driver account. If no vehicles are registered, it displays an empty state message.

<p align="center">
  <img width="900" alt="Vehicle Registration" src="https://github.com/user-attachments/assets/cda27e90-6839-488c-9941-eb51db9fff18" />
</p>

**Vehicle Registration**  
This screen allows drivers to register a vehicle by entering its basic and technical information, such as plate, brand, model, seats, fuel type, transmission, and engine size.

<p align="center">
  <img width="900" alt="Finance Dashboard" src="https://github.com/user-attachments/assets/d28cc483-5b01-44c3-acef-f32c712617b2" />
</p>

**Finance Dashboard**  
This dashboard gives drivers an overview of their financial activity, including income, expenses, balance, receipt status, and recent expense records.

<p align="center">
  <img width="900" alt="Receipt History" src="https://github.com/user-attachments/assets/31fd8064-ca0b-481f-9402-0bca0589eadd" />
</p>

**Receipt History**  
This screen shows the payment receipts submitted by guardians. Drivers can review their status and track pending, approved, or rejected records.

<p align="center">
  <img width="900" alt="Guardian Dashboard" src="https://github.com/user-attachments/assets/dbab08bd-de3f-4ffc-a6e6-e1ab559918a0" />
</p>

**Guardian Dashboard**  
This dashboard is the main entry point for guardians. It provides quick access to student management and payment receipt features.

<p align="center">
  <img width="900" alt="Student Management" src="https://github.com/user-attachments/assets/4fbb70e5-f733-445d-af50-f6550fefcc86" />
</p>

**Student Management**  
This screen allows guardians to view and manage the active students linked to their account. If there are no students, it shows an empty state with an option to register one.

<p align="center">
  <img width="900" alt="Student Registration" src="https://github.com/user-attachments/assets/c9461c9b-d73b-4619-99a4-ec267913c2e0" />
</p>

**Student Registration**  
This screen allows guardians to register a student by entering personal, address, and tutor contact information.

<p align="center">
  <img width="900" alt="Payments Screen" src="https://github.com/user-attachments/assets/9507dd9f-acfd-4f86-a8bb-2c4bee64f307" />
</p>

**Payments Screen**  
This screen allows guardians to upload and track payment receipts. It also shows receipt status and supports filtering by month.

---

# 4. Video

[Project Explanation and Advances Video](https://youtu.be/-ASDWnqcexs)

---

# 5. Project Management

## 5.1 Weekly Meetings Log

Weekly meetings are conducted to ensure alignment, task distribution, and progress tracking. Each team member answers:

- What did I do last week?
- What will I do this week?
- Are there any obstacles?

---

### Week 1

**Activities**
- Discussed different approaches for the making of various diagrams associated with the app.
- Worked towards the planning of the second sprint

**Obstacles**
- None identified.

---

### Week 2

**Completed**
- Distributed worked across team members and started planning on which user stories we would work first.
- Identified the complexity of said user stories through a "planning poker" in which all team members participated.

**Obstacles**
- None identified.

---

### Week 3

**Completed**
- Completed several user stories and made "mockups" on how they should work for the mvp.
- Started planning for the video of advances made during this sprint.


**Obstacles**
- None identified.

---

### Week 4

**Completed**
- Completed the merge of all user stories in which the team had been working on.
- Tested the application and its consistency after the merge


**Obstacles**
- Initial difficulties were seen as the merge process took place.

---

### Week 5

**Activities**
- Checked the progress on our backlog and updated information on the project Wiki.
- Started working on more complex user stories like the route/map view and interface.


**Obstacles**
- None identified.

## 5.2 Sprint Retrospective

At the end of the development cycle, the team conducted a retrospective analysis.

### What should we continue doing?

- Using GitHub Issues for clear task tracking.
- Defining acceptance criteria and complexity before implementation.
- Maintaining version control discipline.
- Conducting structured meetings in which the team can discuss any kind of topic about the development of the project.

### What should we start doing?

- Work more closely in the event of possible complications during the development of a user story/module.
- Increase intermediate documentation of what is being worked on.

### What should we stop doing?

- Delaying documentation updates.
- Leaving integration tasks for the final stages.


## 5.3 Requirements

During this sprint the team advanced on different modules and user stories of the app.

- The user account creation
- The user authentication
- The development of different views for each type of user
- The consistency of the database for said users

This block/module was fully developed by Tomás Sepúlveda and Juan Pablo Restrepo

---

- The guardian payments and records
- Vehicle registration
- Vehicle list
- Finance Dashboard
- Receipt history
- Payments screen

This block/module has been developed by Julián Jimenez and Miguel Angel Ortiz

---

- Student management
- Student registration 

This block/module has been developed by Samuel Herrera

---

- Daily route generation
- Map interface
- Maps API connection 

This module is currently being developed by Miguel Angel Ortiz

---

