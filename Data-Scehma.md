# Data Scehma

[Diagram](https://drive.google.com/open?id=0B9pbwVjFNX0yaFdGRHluNENWakU)

## Relationships

* Media Target
* Board Member
* Advisor
* Funded
* Investor
* Applicant
* Inventor
* Founders
* Entrepreneurial Resources Provider

### Acquire
* Name
* Type (picklist)
* Description
* Amount
* Date
* Source URL


### Partner

* Type (picklist)
* Date Partnered
* Description
* Source URL

### Spun Off

* Department
* Chair
* Details of Institutional Involvement

### Worked For

* Start Date
* End Date
* Role


## Entities

### Research Institution
* Name
* Year Founded
* Description
* Research Institution Type (picklist)
* Products Category (picklist)
* Industry / Sector (picklist)
* Website
* Address
* City
* State/Provence
* Zip Code
* Country
* Phone
* Email
* Number of employees
* Annual turn over
* Source Website 1
* Source Website 2
* LinkedIn Profile
* Relationships
   * Spun off (SpinOff)
   * Founded (Person)
   * Board Member (Person)
   * Acquire (Organization, Research Institution, SpinOff)
   * Partner (Organization, Research Institution, SpinOff)

### SpinOff
* Name
* Status (picklist)
* Type of Spinoff (picklist)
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
* Website
* Address
* City
* Zip Code
* Country
* Phone
* Email
* Number of employees
* Annual turn over
* Source Website 1
* Source Website 2
* LinkedIn Profile
* Relationships
   * Founded (Person)
   * Board Member (Person)
   * Acquire (Organization, Research Institution, SpinOff)
   * Partner (Organization, Research Institution, SpinOff)

### Organization
* Name
* Organization type(picklist)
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
* Website
* Address
* City
* Zip Code
* Country
* Phone
* Email
* Number of employees
* Annual turn over
* Source Website 1
* Source Website 2
* LinkedIn Profile
* Relationships
   * Founded (Person)
   * Board Member (Person)
   * Acquire (Organization, Research Institution, SpinOff)
   * Partner (Organization, Research Institution, SpinOff)
   * Spun off (SpinOff)

### Investment Firm
* Name
* Investment firm type(picklist)
* Status (picklist)
* Year Founded
* Business Activity Details
* Description
* Logo
* Industry / Sector (picklist)
* Area of Technology Application (picklist)
* Website
* Address
* City
* Zip Code
* Country
* Phone
* Email
* Number of employees
* Annual turn over
* Source Website 1
* Source Website 2
* LinkedIn Profile
* Relationships
   * Founded (Person)
   * Board Member (Person)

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
   * Works For (Spin Off, Organization, Research Institution, Investment Firm)

### Investment
* Name
* Description
* Investment Type (picklist)
* Stage (picklist)
* Round (picklist)
* Amount
* Date
* Details
* Source URL
* Relationships
   * Investor (Spin Off, Organization, Research Institution, Investment Firm)
   * Funded (Spin Off, Organization, Research Institution)
   * Adviser (Person)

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
   * Applicant (Spin Off, Organization, Research Institution)
   * Inventor (Person)

### Media Mention
* Title
* Event Type (picklist)
* Date
* Details
* Categories
* Source
* Relationships
   * Media Target (SpinOff, Organization,Research Institution, Investment Firm, Person, Patent, Investment)

### Entrepreneurial Resources
* Name
* Entrepreneurial Resources Type
* Services
* Area of Assistance
* Specific Need
* Phase of Development
* Industry / Sector
* Website
* Address
* City
* Zip Code
* Country
* Phone
* Email
* Source
* Description
* Relationships
     * Media Target (SpinOff, Organization,Research Institution, Investment Firm)
