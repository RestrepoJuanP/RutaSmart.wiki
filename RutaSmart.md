# 1. Introduction

## 1.1 Product Perspective

RutaSmart is a digital platform for **school transportation management**. It modernizes and optimizes daily operations for **school transport drivers and small fleet owners**, reducing reliance on manual planning and paper-based administration.

At a high level, RutaSmart consists of **client applications** (Driver App, Parents App/Portal, and an Administrative Web Panel) that communicate with a centralized **RutaSmart Backend API**. The backend integrates with external services for **maps (geocoding/routing/navigation)** and **notifications**, and persists operational data in a **cloud database**.

### Relationship to other systems (ecosystem context)

RutaSmart depends on third-party services to deliver core capabilities:

- **Maps API (External Service):** Provides address geocoding and route calculation/optimization support, enabling map-based route visualization and navigation.
- **Notification Service (External Service):** Sends push notifications/reminders to support attendance confirmations, alerts, and operational communication.
- **Cloud Database:** Stores user accounts, roles, student records, attendance confirmations, payments status, maintenance logs, and notifications.

> **Future integration:** A **Payment Gateway** may be incorporated in later versions to support online payments.

### Major elements (high-level block diagram)
<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/16155b53-4350-485c-97d1-f40a8ce4ad6d" />

### Block Diagram more specific in the Backend (White Style)
<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/b47c0799-6021-415b-b3ce-e81a33d2ff19" />

### Block Diagram more specific in the Backend (Black Style)
<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/8466f459-6147-4d0d-b86c-a3bb6dcb43fd" />

### Interfaces and operating constraints

#### a) System interfaces
- **Client Apps → Backend API:** All user actions (registration, authentication, student management, attendance confirmation, route requests) are sent to the backend.
- **Backend API → Cloud Database:** CRUD operations and persistence for system entities.
- **Backend API → Maps API:** Used for **geocoding** (address → coordinates) and **routing/navigation** (route calculation and map display).
- **Backend API → Notification Service:** Used for daily reminders, alerts, and push notifications.

#### b) User interfaces
- **Driver Mobile App:** Route planning/visualization, student management, attendance-based filtered lists, and operational alerts.
- **Parents App / Portal:** Receives reminders and confirms daily attendance; receives route/arrival-related notifications when enabled.
- **Administrative Web Panel:** Role management and administrative configuration.

#### c) Hardware interfaces
- **Mobile devices** (Android/iOS) for driver and parent usage.
- **GPS/location services** from the mobile device for navigation and proximity-triggered notifications (when enabled).
- **Web browser** for administrative functions.

#### d) Software interfaces
- **Maps Provider SDK/API** (e.g., Google Maps / Mapbox) for mapping and routing functions.
- **Push Notifications Provider** (platform push services or third-party notification service).
- Optional: external identity services (if used for authentication in future).

#### e) Communications interfaces
- Internet connectivity (Wi-Fi/mobile data) is required for:
  - syncing attendance confirmations
  - calculating and retrieving routes
  - delivering notifications
  - updating records in real time

#### f) Memory
- Client apps may cache essential information (e.g., student list, last planned route) to reduce repeated requests and improve usability.
- The backend stores operational records in a cloud database with defined retention and integrity policies (detailed in database requirements).

#### g) Operations
- Daily operation depends on:
  - parents confirming attendance (or driver updating attendance status when applicable)
  - backend generating an optimized route based on confirmed students
  - notifications delivering reminders and alerts during peak route times (morning/afternoon)

#### h) Site adaptation requirements
RutaSmart should support variability across contexts such as:
- different city/region address formats (affecting geocoding quality)
- different route schedules (morning/afternoon, multiple routes)
- multiple vehicles and varying capacities per driver/fleet
- configurable notification preferences depending on stakeholder needs

---

## 1.2 Product Functions

RutaSmart provides an integrated set of functions to support the operational, administrative, and financial management of school transportation services. The system combines logistics optimization, student management, communication, and vehicle oversight within a unified platform.

At a high level, the product includes the following functional capabilities:

### User and Role Management
- User registration and authentication.
- Role-based access control (driver, guide, parent/guardian, administrator).

### Student Management
- Creation, update, deactivation, and listing of student records.
- Storage of student address and guardian contact information.
- Status management (active/inactive).

### Daily Attendance Confirmation
- Daily attendance confirmation by parents/guardians.
- Visualization of confirmed and non-attending students for drivers.
- Filtered lists based on attendance status.

### Route Planning and Optimization
- Automatic ordering of stops based on confirmed students.
- Calculation of optimized routes using mapping services.
- Map-based visualization of routes and stops.
- Navigation support through integrated mapping tools.

### Boarding and Drop-off Verification
- Registration of student boarding status.
- Registration of student drop-off status.
- Visual indicators of student trip progress.

### Notification and Alerts System
- Daily reminders for attendance confirmation.
- Operational alerts (e.g., route updates, delays).
- Maintenance and payment-related notifications.
- Push notifications for parents and drivers.

### Payments Management (MVP – Manual Registration)
- Manual registration of payment status per student.
- Visualization of paid/unpaid status.
- Payment status filtering.

### Vehicle Maintenance Management
- Maintenance record registration (type, date, mileage).
- Maintenance history tracking.
- Configurable maintenance reminders.

### Financial Tracking (Planned / Iterative)
- Registration of operational expenses (e.g., fuel, tolls).
- Monthly income vs. expense summaries.
- Basic financial reporting visualization.

These functions are designed to operate cohesively, allowing drivers to manage routes, administrative tasks, vehicle maintenance, and communication within a single digital environment tailored specifically for school transportation services.

---

## 1.3 User Characteristics

RutaSmart is designed for multiple stakeholder groups involved in school transportation services. Each group presents different levels of technical expertise, usage patterns, and operational expectations.

### Primary Users

#### School Transport Drivers / Small Fleet Owners
- Typically manage routes manually using paper lists, messaging apps, or spreadsheets.
- Educational level: secondary education or technical training.
- Technical expertise: basic to intermediate smartphone usage.
- Usage context: time-critical environment, especially during morning pickup and afternoon drop-off.
- Key needs:
  - Fast access to route information.
  - Clear student status visualization.
  - Minimal interaction steps during active routes.
  - Reliable and simple administrative tools.

Because drivers operate vehicles, the interface must minimize cognitive load and avoid complex interactions while driving.

---

### Secondary Users

#### Guides / Assistants (for larger buses)
- Support attendance management and student supervision.
- Technical expertise: basic to intermediate smartphone usage.
- Usage context: active supervision of children while updating boarding status.
- Key needs:
  - Clear and quick marking of boarding/drop-off status.
  - Simple visual feedback after each action.

---

#### Parents / Guardians
- Responsible for confirming daily attendance and monitoring service updates.
- Educational level: varies widely.
- Technical expertise: ranges from basic to advanced.
- Usage context: short, quick interactions (e.g., confirming attendance in one or two taps).
- Key needs:
  - Clear daily status of their child.
  - Reliable notifications.
  - Transparent payment information.
  - Simple and intuitive interface.

---

### Administrative Users

#### System Administrators
- Manage user accounts, roles, and configuration settings.
- Technical expertise: intermediate to advanced.
- Usage context: web-based administrative tasks.
- Key needs:
  - Structured data management tools.
  - Access control configuration.
  - Monitoring of system records.

---

### Usability and Accessibility Considerations

Given the diversity of users:

- Interfaces must use clear visual hierarchy and readable typography.
- Color-coded status indicators must be intuitive and consistent.
- Actions must require minimal steps.
- The system should support users with limited technical skills.
- Interaction design should reduce distractions during operational use.

RutaSmart prioritizes clarity, efficiency, and ease of interaction to accommodate users with varying levels of digital literacy while maintaining operational safety and reliability.

---

## 1.4 Limitations

RutaSmart is subject to technical, regulatory, operational, and security constraints that limit design and implementation options.

### Regulatory Policies

- The system handles personal data of minors (students) and guardians.
- Data processing must comply with applicable data protection and privacy regulations.
- Location-related data must be managed with appropriate consent and access control.

---

### Hardware Limitations

- The system depends on mobile devices (Android/iOS) with GPS capabilities.
- Performance may vary on low-end or older smartphones.
- GPS accuracy may be affected by environmental factors (urban density, signal interference).
- Battery consumption may increase due to map usage and notifications.

---

### Interfaces to Other Applications

- Route optimization and geocoding depend on third-party Maps API services.
- Notification delivery depends on external push notification providers.
- Future payment gateway integration may introduce additional regulatory and technical constraints.

Service disruptions in third-party systems may impact RutaSmart functionality.

---

### Parallel Operation

- The system must support concurrent access by multiple users (drivers, parents, administrators).
- Peak usage periods (morning and afternoon routes) may increase system load.
- Performance depends on backend scalability and network conditions.

---

### Audit Functions

- The system must store historical records of:
  - Attendance confirmations.
  - Payment registrations.
  - Maintenance logs.
- Data integrity must be preserved to allow traceability and operational review.

---

### Control Functions

- Role-based access control restricts access to sensitive information.
- Parents may only access their own child’s information.
- Drivers may only access students assigned to their routes.
- Administrative users have elevated configuration permissions.

---

### Quality Requirements

- The system must provide reliable route information.
- Notifications should be delivered within acceptable operational timeframes.
- Data persistence must prevent accidental loss of operational records.
- System availability is especially critical during peak route hours.

---

### Criticality of the Application

- While RutaSmart is not a life-critical system, it supports transportation of minors.
- Operational errors (e.g., incorrect attendance status) may impact safety and trust.
- Therefore, reliability and data consistency are essential.

---

### Safety and Security Considerations

- Authentication mechanisms are required to prevent unauthorized access.
- Sensitive data must be transmitted using secure communication protocols.
- The interface must minimize driver distraction during route execution.
- Boarding and drop-off verification must be clear to reduce operational mistakes.

---

### Physical and Mental Considerations

- Drivers operate vehicles while interacting with the system; therefore:
  - Interactions must be simple and limited during active driving.
  - Visual elements must be clearly distinguishable.
- The system should reduce cognitive load by presenting only relevant information at each stage of operation.

These limitations define boundaries within which RutaSmart must be designed and implemented.

---

# 2. References

This section provides additional supporting information for the Software Requirements Specification (SRS). The items described below serve as contextual material to support understanding, validation, and traceability of the requirements.

Unless explicitly stated, the information contained in this section is **not considered formal requirements**, but rather supporting documentation.

---

## 2.1 Examples of Inputs and Outputs

### Example Inputs
- Student registration data:
  - Name
  - Home address
  - Guardian contact information
- Daily attendance confirmation:
  - Student ID
  - Date
  - Attendance status (Confirmed / Not Attending)
- Maintenance record:
  - Vehicle ID
  - Maintenance type
  - Date
  - Mileage
- Payment record:
  - Student ID
  - Payment date
  - Amount
  - Status

### Example Outputs
- Optimized route displayed on a map with ordered stops.
- Filtered list of students based on daily confirmation.
- Monthly payment status report.
- Maintenance alert notification.
- Summary of monthly income vs. expenses.

These examples illustrate expected system behavior but do not constitute requirements by themselves. Formal requirements are defined in Section 3.

---

## 2.2 Supporting and Background Information

The following documents and artifacts were used as input for defining this SRS:

- Product Vision Board.
- Prioritized Product Backlog (MoSCoW method).
- MVP prototype and interface mockups.
- System block diagram.
- Business objectives and adoption goals.

These materials provide strategic and operational context and are used for traceability purposes.

---

## 2.3 Description of the Problems to be Solved

RutaSmart addresses the following identified problems in school transportation services:

- Inefficient manual route planning that does not adapt to daily attendance changes.
- Paper-based administrative management of payments and service records.
- Lack of preventive vehicle maintenance tracking.
- Limited visibility of operational expenses and profitability.
- Inefficient communication between drivers and parents.

The software aims to digitalize and integrate these processes into a centralized platform.

---

## 2.4 Cost Considerations (Contextual Information)

The system is designed to reduce operational costs for drivers by:

- Reducing fuel consumption through route optimization.
- Reducing paper usage through digital records.
- Preventing costly vehicle repairs via maintenance alerts.

No formal cost analysis study is included in this SRS. Cost reduction objectives are considered business goals and not enforceable software requirements unless explicitly defined in Section 3.

---

## 2.5 Special Packaging and Security Instructions

At this stage:

- No special export restrictions are identified.
- Source code will be managed in a version-controlled repository (GitHub).
- Deployment is expected to follow secure cloud hosting practices.
- Communication between client and backend must use secure protocols (e.g., HTTPS).

Unless explicitly defined in Section 3 as constraints, these practices are considered operational guidelines and not standalone requirements.

---

## 2.6 Inclusion Statement

Only the requirements defined in Section 3 (Specific Requirements) are considered binding and verifiable software requirements.

All information in this section is provided as supporting material and does not, by itself, constitute mandatory requirements unless explicitly referenced in Section 3.

---

# 3. Specific Requirements

This section defines the formal functional requirements of RutaSmart.  
Each requirement in this section is:

- Necessary  
- Implementation-free (describes *what*, not *how*)  
- Unambiguous  
- Consistent  
- Complete  
- Singular  
- Feasible  
- Traceable to stakeholder needs and backlog items  
- Verifiable  

All requirements are uniquely identified using the prefix **FR** (Functional Requirement).

---

## 3.1 Functional Requirements

### User and Access Management

**FR01.** The system shall allow a driver to create a user account by providing name, phone number, email address, and password.

**FR02.** The system shall authenticate registered users before granting access to protected functionalities.

**FR03.** The system shall assign a role to each user account.

**FR04.** The system shall restrict access to functionalities based on the user’s assigned role.

---

### Student Management

**FR05.** The system shall allow a driver to create a student record including name, address, and guardian contact information.

**FR06.** The system shall allow a driver to update a student record.

**FR07.** The system shall allow a driver to deactivate a student record.

**FR08.** The system shall display a list of all active students assigned to a driver.

---

### Daily Attendance Confirmation

**FR09.** The system shall allow a parent to confirm whether a student will use the service for a specific date.

**FR10.** The system shall store the attendance status of each student for each operational date.

**FR11.** The system shall display to the driver a list of students filtered by confirmed attendance status for a specific date.

---

### Route Planning and Visualization

**FR12.** The system shall generate a route based on the addresses of students confirmed for a specific date.

**FR13.** The system shall display the generated route on a map interface.

**FR14.** The system shall display the ordered list of stops included in a generated route.

**FR15.** The system shall allow the driver to initiate navigation for a generated route.

---

### Boarding and Drop-off Verification

**FR16.** The system shall allow the driver or guide to register that a student has boarded the vehicle.

**FR17.** The system shall allow the driver or guide to register that a student has been dropped off at the destination.

**FR18.** The system shall display the boarding and drop-off status of each student for a specific route.

---

### Payments Management (MVP)

**FR19.** The system shall allow the driver to register the payment status of a student for a defined billing period.

**FR20.** The system shall display the payment status of each student.

---

### Vehicle Maintenance Management

**FR21.** The system shall allow the driver to register a vehicle maintenance record including date, maintenance type, and mileage.

**FR22.** The system shall store historical maintenance records associated with a vehicle.

**FR23.** The system shall generate a maintenance alert when a predefined maintenance condition is reached.

---

### Notifications

**FR24.** The system shall send a notification to parents requesting daily attendance confirmation.

**FR25.** The system shall notify the driver of pending maintenance alerts.

**FR26.** The system shall record notification delivery events.

---

All functional requirements defined above are traceable to stakeholder needs identified in the Product Vision Board and prioritized backlog items.

---

## 3.2 Usability Requirements

The following usability requirements define measurable criteria related to effectiveness, efficiency, and user satisfaction within specific contexts of use. Each requirement is uniquely identified using the prefix **UR** (Usability Requirement).

---

### Effectiveness

**UR01.** The system shall enable a parent to confirm a student’s daily attendance in no more than three user interactions from the main screen.

**UR02.** The system shall allow a driver to access the list of confirmed students for a specific date in no more than three user interactions after authentication.

---

### Efficiency

**UR03.** The system shall display the generated route on the map within five seconds after the driver requests route generation, under normal network conditions.

**UR04.** The system shall register a boarding or drop-off action and update the student’s status on the screen within two seconds after user confirmation.

---

### Satisfaction and Learnability

**UR05.** The system shall present status information (attendance, payment, maintenance) using consistent visual indicators across all relevant interfaces.

**UR06.** The system shall provide immediate visual feedback after a user action that modifies operational data (e.g., attendance confirmation, boarding registration, payment status update).

---

All usability requirements defined above are measurable and verifiable through usability testing and performance observation in real operational contexts.

---

## 3.3 Logical Database Requirements

The following requirements define the logical data model characteristics of RutaSmart.  
Each requirement is identified with the prefix **DR** (Database Requirement) and specifies constraints related to data types, access, relationships, integrity, and retention.

---

### Data Types and Storage

**DR01.** The system shall store user information including unique user identifier, name, contact information, authentication credentials, and assigned role.

**DR02.** The system shall store student information including unique student identifier, name, address, guardian contact information, and operational status.

**DR03.** The system shall store attendance records including student identifier, date, and attendance status.

**DR04.** The system shall store vehicle maintenance records including vehicle identifier, maintenance type, date, and mileage.

**DR05.** The system shall store payment records including student identifier, billing period, payment amount, payment date, and payment status.

---

### Frequency of Use

**DR06.** The system shall allow daily read and write operations for attendance records during operational route hours.

**DR07.** The system shall support frequent read operations of student records by drivers during route execution.

---

### Access Capabilities

**DR08.** The system shall restrict access to student records to authorized users based on role.

**DR09.** The system shall allow parents to access only the records associated with their linked student identifiers.

---

### Entities and Relationships

**DR10.** The system shall maintain a relationship between drivers and assigned students.

**DR11.** The system shall maintain a relationship between vehicles and their associated maintenance records.

**DR12.** The system shall maintain a relationship between students and their attendance records.

---

### Integrity Constraints

**DR13.** The system shall ensure that each stored entity has a unique identifier.

**DR14.** The system shall prevent the creation of attendance records for non-existent student identifiers.

**DR15.** The system shall prevent the deletion of a vehicle record if maintenance records are associated with it.

---

### Data Retention

**DR16.** The system shall retain attendance records for a minimum of one operational year.

**DR17.** The system shall retain maintenance and payment records for a minimum of two operational years.

---

All logical database requirements defined above are verifiable through database schema inspection, access control validation, and data lifecycle testing.

---

## 3.4 Constraints

The following constraints limit the design and implementation options of RutaSmart due to external standards, regulatory requirements, and project limitations.  
Each constraint is identified with the prefix **CR** (Constraint Requirement).

---

### Regulatory and Legal Constraints

**CR01.** The system shall comply with applicable data protection and privacy regulations related to the processing of personal data of minors and guardians.

**CR02.** The system shall restrict access to personal and location-related data according to defined user roles.

---

### Technology Constraints

**CR03.** The system shall operate on mobile devices running supported Android or iOS versions.

**CR04.** The system shall rely on an external Maps API service for geocoding and route visualization.

**CR05.** The system shall use secure communication protocols for data transmission between client applications and backend services.

---

### Project Scope Constraints

**CR06.** The initial version (MVP) shall include manual payment registration and shall not include integrated electronic payment processing.

**CR07.** The initial version (MVP) shall support one primary route per driver per operational schedule (e.g., morning and afternoon).

---

### Operational Constraints

**CR08.** The system shall require internet connectivity to generate routes and synchronize attendance data.

**CR09.** The system shall support concurrent access by multiple users during peak operational periods.

---

### Security Constraints

**CR10.** The system shall require user authentication before granting access to protected system functionalities.

**CR11.** The system shall enforce role-based authorization for access to operational and administrative data.

---

These constraints define mandatory boundaries for the system architecture and implementation and must be considered during design and development phases.

---

# 4. Vehicle Management

## 4.1 Vehicle Registration

The system shall allow the transporter to register vehicles associated with their account.

### Functional Description

The transporter shall enter vehicle information through a structured form within the mobile application.

### Required Data

- License plate number  
- Brand  
- Model  
- Year  
- Passenger capacity  
- Insurance policy number  
- Document expiration dates (insurance, technical inspection, regulatory documents)  
- Vehicle status (Active / Inactive)  

### Business Rules

- Only one vehicle may be assigned as active per route.  
- The license plate must be unique within the system.  
- Expiration dates must enable automatic alert generation.  

---

# 5. Maintenance Management

## 5.1 Maintenance Registration

The system shall allow the transporter to register maintenance events for each vehicle.

### Data Stored

- Associated vehicle  
- Maintenance type (Preventive / Corrective)  
- Description  
- Date  
- Mileage  
- Cost  
- Service provider (optional)  
- Next recommended maintenance date (optional)  

### Business Rules

- Each maintenance record must be linked to a specific vehicle.  
- The system shall allow historical maintenance consultation.  
- The recorded cost shall automatically impact the financial module as an expense.  

---

## 5.2 Maintenance History Consultation

The transporter shall be able to:

- View a chronological list of maintenance records  
- Filter maintenance records by vehicle  
- View accumulated maintenance costs per period  
- View upcoming scheduled maintenance events  

---

## 5.3 Vehicle Document and Maintenance Alerts

The system shall automatically generate alerts when:

- A vehicle document is close to expiration (configurable threshold: 7, 15, or 30 days before expiration)  
- The defined mileage threshold for preventive maintenance is reached  

### Alert Visibility

Alerts shall be visible in:

- Main dashboard  
- Notification center  
- Push notifications (if enabled)  

---

# 6. Financial Management

## 6.1 Income Registration

The system shall automatically record income when a payment associated with an invoice is registered.

### Stored Data

- Amount  
- Date  
- Associated student  
- Associated route  
- Payment method  

---

## 6.2 Expense Registration

The transporter shall be able to manually register expenses.

### Expense Categories

- Fuel  
- Maintenance  
- Tolls  
- Insurance  
- Other  

### Stored Data

- Category  
- Description  
- Date  
- Amount  
- Associated vehicle (optional)  

---

## 6.3 Monthly Financial Summary

The system shall provide a financial dashboard including:

- Total monthly income  
- Total monthly expenses  
- Net profit  
- Expenses categorized by type  
- Monthly comparison view  

---

# 6.4 Student Management

## 6.4.1 Student Registration

The system shall allow the transporter to register new students in the mobile application.

### Functional Description

The transporter shall enter student information through a structured registration form.  
Each student shall be associated with at least one guardian and optionally assigned to a route.

### Required Data

- First name  
- Last name  
- Identification number  
- School name   
- Pickup address  
- Drop-off address (if different)  
- Associated guardian  
- Contact phone number 
- Student status (Active / Inactive)  

### Business Rules

- Each student must be associated with at least one guardian.  
- A student cannot be assigned to more than one active route for the same schedule.  
- Student information must be editable only by authorized users.  
- Inactive students shall not appear in active route lists.  

---

## 6.4.2 Student Information Consultation

The system shall allow authorized users to consult and update student information.

### Functional Capabilities

- View student profile information  
- Edit student data  
- View assigned route  
- View boarding history  
- View billing history  

---

# 6.5 Route Assignment Management

## 6.5.1 Student Assignment to Route

The system shall allow the transporter to assign students to specific routes.

### Functional Description

The transporter shall select a route and assign one or more students based on availability and capacity.

### Business Rules

- The number of assigned students shall not exceed the vehicle passenger capacity.  
- A student may only be assigned to one active route per schedule.  
- Route assignment shall record the assignment start date.  
- The system shall allow reassignment while preserving historical records.  

---

# 6.6 Boarding Management

## 6.6.1 Boarding Registration

The system shall allow the transporter to register boarding events for each student.

### Functional Description

During route execution, the transporter shall mark students as:

- Boarded  
- Dropped off  

Each event shall generate a timestamped record.

### Stored Data

- Student  
- Route  
- Event type (Boarded / Dropped off)  
- Date and time  
- Validation status  
- Recorded by (Transporter)  

### Business Rules

- A boarding event must occur before a drop-off event on the same trip.  
- The system shall prevent duplicate boarding events for the same student within the same route session.  
- Each event shall automatically trigger a notification to the associated guardian.  

---

## 6.6.2 Boarding History Consultation

The system shall allow authorized users to consult historical boarding records.

### Functional Capabilities

- Filter by student  
- Filter by date range  
- Filter by route  
- View event timestamps  
- Export boarding history (optional feature)  

---

## 6.6.3 Real-Time Boarding Status

The system shall provide real-time status visibility for guardians.
---

# 6.7 Attendance Management

## 6.7.1 Attendance Declaration

The system shall allow guardians to declare whether a student will attend the transportation service on a specific date.

### Functional Description

Guardians shall be able to indicate attendance status for each scheduled transportation day through the mobile application.

### Attendance Options

- Attending  
- Not Attending  

### Required Data

- Student  
- Selected date  
- Attendance status  
- Timestamp of declaration  

### Business Rules

- Attendance must be declared before a configurable daily cutoff time (e.g., 6:00 AM).  
- After the cutoff time, attendance status cannot be modified unless authorized by the transporter.  
- If no attendance is declared, the system shall assume the student is attending by default.  
- Each declaration shall be stored for historical tracking.  

---

## 6.7.2 Route Impact and Update

The system shall automatically update the route student list based on attendance declarations.

### Functional Behavior

- Students marked as "Not Attending" shall be excluded from the active route list for that date.  
- The transporter shall be able to view a daily attendance summary before starting the route.  
- The system shall recalculate the expected passenger count dynamically.  

---

### Status Indicators

- Pending pickup  
- Boarded  
- In transit  
- Arrived  

### Business Rules

- Status updates shall reflect immediately after event registration.  
- Guardians shall only view the status of their associated students.  

---


### Business Rules

- Maintenance records automatically impact expenses.  
- Paid invoices automatically impact income.  

Net profit shall be calculated as:

```
Net Profit = Total Income – Total Expenses
```
---

# 6.8 Real-Time Map Management

## 6.8.1 Interactive Map View

### Functional Description

The system shall display an interactive map that supports:

- Pan and zoom gestures
- Route recentering (focus on current vehicle position)
- Map layer controls (standard / satellite, optional)
- Marker interaction (tap markers to view details)

Two perspectives shall be available:

- Transporter View: operational map to execute the route
- Guardian View: tracking map for visibility and safety

---

### Required Data

- Active route identifier
- Vehicle last known location (latitude, longitude, timestamp)
- Student pickup/drop-off coordinates
- Current route session status (Not started / In progress / Finished)

---

### Business Rules

- The map shall only display real-time tracking when a route session is In progress.
- If there is no active route session, the map shall show route information in static mode (route path + stops) or show a “No active route” message.
- Guardians shall only be able to view the map for routes where they have an associated student (privacy rule).

---

# 7. Video

[Project Explanation Video](https://youtu.be/-Zv2KQbAlSs?si=titOZXKUJkxCe1b9)
---
# Project Management 

## Top 10 requirements

### US-01

- As a transporter, I want to register my account so I can access the system.

### US-02

- As a transporter, I want to register vehicles so I can manage my fleet.

### US-03

- As a transporter, I want to create routes so I can plan daily operations.

### US-04

- As a transporter, I want to assign students to routes so I can organize boarding.

### US-05

- As a transporter, I want to register boarding events so I can track each student.

### US-06

- As a guardian, I want to receive notifications when my child boards so I stay informed.

### US-07

- As a transporter, I want to generate monthly invoices so I can bill guardians.

### US-08

- As a transporter, I want alerts for expiring vehicle documents so I remain compliant.

### US-09

- As a guardian, I want to see a real-time map so I can track the vehicle's location.

### US-10

- As a transporter, I want a financial dashboard so I can monitor income and expenses.


## Weekly Meetings

## Week 1  
**Student:**  
- All team members  

### What are you going to do this week?  
- Conduct interviews with transport providers.  
- Research similar technologies and existing solutions in the market.  

### Are there any obstacles in the way?  
- None at this stage.  

---

## Week 2  
**Student:**  
- All team members  

### What did you do last week?  
- Conducted interviews with transport providers.  
- Researched similar technologies and existing solutions.  

### What are you going to do this week?  
- Reviewed the project brief.  
- Set up the GitHub repository.  
- Divided initial roles among team members.  

### Are there any obstacles in the way?  
- None at this stage.  

---

## Week 3  
**Student:**  
- All team members  

### What did you do last week?  
- Reviewed the project brief.  
- Set up the GitHub repository.  
- Divided initial roles among team members.  

### What are you going to do this week?  
- Created the GitHub Project board.  
- Drafted the top 10 user stories (US-01 to US-10).  
- Started the SRS (Software Requirements Specification) document.  

### Are there any obstacles in the way?  
- None at this stage.  

---

## Week 4  
**Student:**  
- All team members  

### What did you do last week?  
- Created the GitHub Project board.  
- Drafted the top 10 user stories.  
- Started the SRS document.  

### What are you going to do this week?  
- Conduct mockup testing using Figma and its AI tools.  

### Are there any obstacles in the way?  
- There were initial disagreements regarding the visual design and overall appearance that the software should have.  

---

## Week 5  
**Student:**  
- All team members  

### What did you do last week?  
- Conducted mockup testing using Figma and its AI tools.  

### What are you going to do this week?  
- Create requirements diagrams.  
- Finalize the SRS document.  
- Produce an explanatory video of the project.  

### Are there any obstacles in the way?  
- The audio quality of the explanatory video was not optimal due to volume inconsistencies among team members’ recordings.  

## Report Retrospective

### What should we continue to do?

- Using GitHub Issues to track individual tasks works well.

- Defining acceptance criteria before coding.

### What should we start doing?

- Clearly defining and distributing the main functionalities among team members, along with their corresponding code implementation.

- Improving team communication during the development and planning of the project.

### What should we stop doing?

- Making progress on tasks without informing the other team members.

- Waiting until "last minute" to update the wiki, contributions should be made incrementally.

---



