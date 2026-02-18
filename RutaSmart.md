

# 1. Introduction

## 1.1 Product Perspective

The RutaSmart System is a mobile application designed to manage school transport operations.

The system interacts with:

- Mobile users (Transporter and Guardian)
- Persistent database storage
- Notification services

### Interfaces

- **User Interface:** Mobile application (Android / iOS)
- **Software Interface:** Relational database system
- **Communication Interface:** Internet connection required
- **Hardware Interface:** Mobile devices (smartphones)

---

## 1.2 Product Functions

The system will provide the following high-level functions:

- Route management
- Student registration and assignment
- Boarding verification
- Billing and payment management
- Financial tracking (income and expenses)
- Vehicle maintenance management
- Alerts and notifications management

---

## 1.3 User Characteristics

### Transporter
- Basic technical skills
- Daily operational usage
- Responsible for routes, vehicles, and boarding registration

### Guardian (Parent)
- Basic/intermediate technical skills
- Occasional usage
- Interested in safety, payments, and notifications

---

## 1.4 Limitations

- The system shall operate exclusively on mobile devices.
- Internet connectivity is required.
- The system must comply with personal data protection regulations.
- The project must operate within academic development constraints.

---

# 2. References

- ISO/IEC/IEEE 29148:2011 Requirements Specification Standard
- Deliverable 1 – Project Integrator 1
- School Transportation Domain Model

---

# 3. Specific Requirements

## 3.1 Functional Requirements

### FR01
The system shall allow the registration of transporters.

### FR02
The system shall allow the registration of vehicles associated with a transporter.

### FR03
The system shall allow the creation of routes.

### FR04
The system shall allow the assignment of students to a route.

### FR05
The system shall register student boarding events.

### FR06
The system shall register student drop-off events.

### FR07
The system shall notify the guardian when a boarding event is recorded.

### FR08
The system shall generate monthly invoices for guardians.

### FR09
The system shall record payments associated with an invoice.

### FR10
The system shall allow guardians to consult their account status.

### FR11
The system shall record transporter expenses.

### FR12
The system shall record transporter income.

### FR13
The system shall generate alerts for vehicle document expiration.

### FR14
The system shall allow consultation of vehicle maintenance history.

### FR15
The system shall allow consultation of active routes.

### FR16
The system shall allow editing of student information.

### FR17
The system shall allow consultation of boarding history.

### FR18
The system shall allow manual alert creation.

### FR19
The system shall authenticate users using unique credentials.

### FR20
The system shall provide a monthly financial summary view.

---

# 3.2 Usability Requirements

### UR01
The system shall allow boarding registration in less than 10 seconds.

### UR02
The system shall allow the transporter to register the complete boarding process of a route with up to 20 students in a maximum time of 3 minutes under normal operating conditions.

### UR03
At least 95% of guardians shall correctly understand the student status (boarded, in transit, arrived) without prior training, validated through usability testing.

### UR04
The system shall provide navigation using a bottom navigation bar.

### UR05
The system shall maintain visual consistency across all screens.

---

# 3.3 Logical Database Requirements

### DBR01
The system shall store transporter information.

### DBR02
The system shall store student and guardian information.

### DBR03
The system shall store boarding history records.

### DBR04
The system shall store invoices and payment records.

### DBR05
The system shall enforce referential integrity between routes and students.

---

# 3.4 Constraints

### C01
The system shall be developed as a mobile application.

### C02
The system shall comply with personal data protection regulations.

### C03
The system shall use persistent data storage.

### C04
The system shall require internet connectivity for operation.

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

### Business Rules

- Maintenance records automatically impact expenses.  
- Paid invoices automatically impact income.  

Net profit shall be calculated as:

```
Net Profit = Total Income – Total Expenses
```


---

# 7. Video


---
# Weekly Meetings

## Week 1  
Student:  

### What did you do last week?
-

### What are you going to do this week?
-

### Are there any obstacles in the way?
-

---

## Week 2  
Student:  

### What did you do last week?
-

### What are you going to do this week?
-

### Are there any obstacles in the way?
-

---

## Week 3  
Student:  

### What did you do last week?
-

### What are you going to do this week?
-

### Are there any obstacles in the way?
-

---

## Week 4  
Student:  

### What did you do last week?
-

### What are you going to do this week?
-

### Are there any obstacles in the way?
-

---

## Week 5  
Student:  

### What did you do last week?
-

### What are you going to do this week?
-

### Are there any obstacles in the way?
-
Overall retrospective

## What should we continue doing? 
-

## What should we start doing? 
-

## What should we stop doing? 

