# Salesforce 30-Day Challenge — TalentBridge

Building a recruitment management application using Salesforce Developer Edition as part of the PermiesIntelli Salesforce 30-Day Challenge.

## Day 1 — Meet Your Client: TalentBridge

**Objective:** Set up a Salesforce Developer Edition org and prepare the foundation for a recruitment agency application.

### What I completed

- Created and configured my Salesforce Developer Edition org.
- Explored Salesforce Lightning Experience, the Sales app, Setup, and Object Manager.
- Located the standard Account object.
- Configured timezone to India Standard Time (Asia/Kolkata).
- Created two fictional client Accounts:
  - Nimbus Software
  - Orbit Fintech
- Explored Salesforce Data Storage and File Storage limits.
- Created this public GitHub learning repository.

### Screenshots

#### Screenshot 1 — Company Information
<img width="1920" height="976" alt="Day01_Company_Information" src="https://github.com/user-attachments/assets/1a8bf224-3703-45bf-96ee-7cc83a71a053" />

#### Screenshot 2 — Timezone
<img width="1920" height="652" alt="Day01_Timezone" src="https://github.com/user-attachments/assets/d3ef4bf7-8ed6-4ba6-af47-a4e1aa64ec63" />

#### Screenshot 3 — Accounts list
<img width="1916" height="573" alt="Day01_Accounts_List" src="https://github.com/user-attachments/assets/94b95377-446f-493b-90e7-3055c34b9289" />

#### Screenshot 4 — Account details
<img width="1900" height="1025" alt="Day01_Account_Details" src="https://github.com/user-attachments/assets/55f47583-bc04-4ae8-a97d-7090034f1b29" />

#### Screenshot 5 — Storage Usage
<img width="1920" height="1016" alt="Day01_Storage_Usage" src="https://github.com/user-attachments/assets/0aaaa2b0-25eb-40c0-8709-cebf88ce7bb4" />


### What I learned

- Salesforce Accounts represent companies and organizations.
- Standard Salesforce objects can be reused instead of creating unnecessary custom objects.
- Organization Edition determines available Salesforce features and limits.
- Data storage and file storage are separate resources.
- Timezone configuration matters when coordinating business activities.

### Business context

TalentBridge is a fictional Hyderabad-based staffing agency that recruits IT professionals for client companies.
This project will progressively develop into a recruitment application for managing clients, candidates, job openings, and recruitment activities.

---

## Day 2 — Job Openings

**Objective:** Create the first custom Salesforce object for managing TalentBridge recruitment requirements.

### What I built

- Created a custom object named **Job Opening** (`Job_Opening__c`).
- Configured the record name as Job Title.
- Created a Lookup Relationship between Job Opening and Account using `Client__c`.
- Created a Status picklist (`Status__c`) with Open, On Hold, and Closed values. Set Open as the default.
- Created a Min Experience number field (`Min_Experience__c`) with 2 digits and 1 decimal place.
- Created three Job Opening records:
  - Salesforce Developer — Nimbus Software — Open — 2 years.
  - QA Engineer — Orbit Fintech — Open — 1 year.
  - Java Lead — Nimbus Software — Closed — 6 years.
- Created an Open Jobs list view filtered by Status equals Open.
- Verified that Job Openings appear in the related list of their respective client Accounts.

### What I learned

- When to create a Salesforce custom object instead of reusing a standard object.
- The difference between standard and custom fields.
- How Lookup Relationships connect custom objects to standard objects.
- How picklists provide controlled choices for business data.
- How list views help users filter and organize records.
- The difference between a field's label and its API name.

### Business context

TalentBridge needs a centralized system to manage job requirements received from its client companies. The Job Opening object provides a structured way to track positions, clients, required experience, and recruitment status.

### Next step

Day 3 — Continue building the TalentBridge recruitment application.

---

*Part of the #PermiesIntelliSF30 challenge.*
