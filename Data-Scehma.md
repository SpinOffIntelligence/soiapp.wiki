# Data Scehma

[Diagram](https://drive.google.com/open?id=0B9pbwVjFNX0yaFdGRHluNENWakU)
![Schema](https://drive.google.com/open?id=0B9pbwVjFNX0yaFdGRHluNENWakU)

## Relationships

* Media Target
* Acquired
* Acquirer
* Board Member
* Advisor
* Funded
* Investor
* Co Applicant
* Applicant
* Inventor
* Founders

### Partner

* Type (picklist)
* Date Partnered
* Description
* Source URL

### Spun Off

* Department
* Chair
* Type of Spinoff (picklist)
* Details of Institutional Involvement

### Teachers

* Start Date
* End Date
* Post

### Worked For

* Start Date
* End Date
* Role


## Entities

### University
* Name
* Year Founded
* Description
* Type (picklist)
* Programs (picklist)
* Website
* Address
* City
* State/Provence
* Zip Code
* Country
* Phone
* Email
* Number of students
* Source Website 1
* Source Website 2
* LinkedIn Profile
* Relationships
   * Teachers (Person)
   * Spun off (SpinOff)

### SpinOff
* Name
* Status (picklist)
* Year Founded
* Business Activity Details
* Description
* Logo
* Products/Technology
* Products Category (picklist)
* Industry / Sector (picklist)
* Areas of Technology Application (picklist)
* Phase of Development (picklist)
* Business Model (picklist)
* Annual TurnOver
* Website
* Address
* City
* Zip Code
* Country
* Phone
* Email
* Number of employees
* Source Website 1
* Source Website 2
* LinkedIn Profile
* Relationships
   * Founded (Person)
   * Board Member (Person)
   * Partner (Company, University)

### Company
* Name
* Type (picklist)
* Status (picklist)
* Year Founded
* Business Activity Details
* Description
* Logo
* Products/Technology
* Products Category (picklist)
* Industry / Sector (picklist)
* Areas of Technology Application (picklist)
* Phase of Development (picklist)
* Business Model (picklist)
* Annual TurnOver
* Website
* Address
* City
* Zip Code
* Country
* Phone
* Email
* Number of employees
* Source Website 1
* Source Website 2
* LinkedIn Profile
* Relationships
   * Founded (Person)
   * Board Member (Person)
   * Partner (Company, University)


### People
* Name
* Academic Title
* Photo
* Short Bio
* Education
* Areas of Expertise (picklist)
* Phone
* Fax
* Email
* Address
* City
* Zip Code
* Country
* Publications
* Relationships
   * Works For (Spin Off, Company, University)

### Acquisition
* Name
* Type (picklist)
* Description
* Amount
* Date
* Source URL
* Relationships
   * Acquired (Company, Spin-Off)
   * Acquirer (Company, Spin-Off)

### Investment
* Name
* Description
* Type (picklist)
* Stage (picklist)
* Round (picklist)
* Amount
* Date
* Details
* Source URL
* Relationships
   * Investor (Company, Person)
   * Funded (Company, SpinOff)
   * Advisor (Person)

### Patent
* Name
* Description
* Patent Number
* Application Date
* Date Granted
* IPC main class
* IPC index class
* Reclasified IPC (MCD)
* IPC-Search file
* Source URL1
* Source URL2
* Relationships
   * Applicant (Company, SpinOff)
   * Co Applicant (Company, SpinOff)
   * Inventor (Person)

### Media Mention
* Title
* Event Type (picklist)
* Date
* Details
* Categories
* Source
* Relationships
   * Media Target (SpinOff, Company, University, Person)