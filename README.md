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

### Screenshots

#### Screenshot 1 — Custom Object
<img width="1920" height="875" alt="Day02_Custom_Object" src="https://github.com/user-attachments/assets/9616b823-bb21-443c-8d59-c75da57b1741" />

#### Screenshot 2 — Custom Fields
<img width="1920" height="836" alt="Day02_Custom_Fields" src="https://github.com/user-attachments/assets/d0fd1a83-2cb4-4dd8-8abd-d6d1548e20de" />

#### Screenshot 3 — All Job Openings
<img width="1918" height="621" alt="Day02_All_Job_Openings" src="https://github.com/user-attachments/assets/ac9dae05-e087-4241-a329-644f39e632b8" />

#### Screenshot 4 — Open Jobs List View
<img width="1920" height="561" alt="Day02_Open_Jobs" src="https://github.com/user-attachments/assets/dfdbb32b-6047-44d5-926f-257d0d916711" />

#### Screenshot 5 — Nimbus Software Relationship
<img width="1323" height="822" alt="Day02_Nimbus_Relationship" src="https://github.com/user-attachments/assets/85183ece-42a2-476f-b35d-13f1f5ed288f" />

#### Screenshot 6 — Orbit Fintech Relationship
<img width="1323" height="821" alt="Day02_Orbit_Relationship" src="https://github.com/user-attachments/assets/56cb2399-62c8-4916-9275-50420514956b" />

### What I learned

- When to create a Salesforce custom object instead of reusing a standard object.
- The difference between standard and custom fields.
- How Lookup Relationships connect custom objects to standard objects.
- How picklists provide controlled choices for business data.
- How list views help users filter and organize records.
- The difference between a field's label and its API name.

### Business context

TalentBridge needs a centralized system to manage job requirements received from its client companies. The Job Opening object provides a structured way to track positions, clients, required experience, and recruitment status.

---

## Day 3 — Candidates and Applications

### What I Built
- Created a custom Candidate object with Email, Phone, and Total Experience fields.
- Created an Application junction object with two Master-Detail relationships: Job Opening and Candidate.
- Configured the Application Stage picklist with Applied, Screening, Interview, Offered, Hired, and Rejected.
- Created a Roll-Up Summary field on Job Opening to automatically count related Applications.
- Created three Candidate records and three Application records.

### Key Learning
Learned how Salesforce uses junction objects to model many-to-many relationships and how Roll-Up Summary fields automatically aggregate related child records.

### Screenshots

#### Screenshot 1 — Candidate Records
<img width="1920" height="576" alt="Day03_Candidate_Records" src="https://github.com/user-attachments/assets/95b9247f-940e-4dea-9a82-e84680911ee5" />
Shows all three candidates: Priya Sharma, Arjun Reddy and Sneha Rao, including their Total Experience values.

#### Screenshot 2 — Application Object Relationships
<img width="1915" height="827" alt="Day03_Application_Object_Config" src="https://github.com/user-attachments/assets/c4450946-6707-4d6f-b128-32c92b7aa1a6" />

Shows the Application object's two Master-Detail fields:
- Job Opening
- Candidate
This demonstrates your junction object.

#### Screenshot 3 — Application Records
<img width="1919" height="593" alt="Day03_Application_Records" src="https://github.com/user-attachments/assets/4c16be24-b16a-429c-b50d-692d0b9f2aeb" />
Shows the three Application records with their Candidate, Job Opening and Stage values.

#### Screenshot 4 — Applicant Count Roll-Up Summary Configuration
<img width="1920" height="940" alt="Day03_Applicant_Count_Roll-Up _Summary_Config" src="https://github.com/user-attachments/assets/052ad7e1-8a4b-4a11-a4f4-a3a872d99ab0" />

Shows the Applicant Count field configuration on Job Opening, including:
- Summarized Object: Applications
- Roll-Up Type: COUNT

#### Screenshot 5 — Final Result — Applicant Count
<img width="1920" height="776" alt="Day03_QA_Engineer_Record_Final" src="https://github.com/user-attachments/assets/7c8f8473-f1ab-4102-b036-ed40404f2a71" />

Shows the Job Opening records with:
- Salesforce Developer: 1
- QA Engineer: 2
This proves that your Roll-Up Summary works.

### Validation
- Salesforce Developer Applicant Count: 1
- QA Engineer Applicant Count: 2

### Bonus Learning
A Roll-Up Summary field cannot be created on Account to count Job Openings because the relationship between Account and Job Opening is Lookup, not Master-Detail.

---

## Day 4 — Rules That Protect the Data

### What I Built
- Created a Candidate validation rule `Experience_Not_Negative` to prevent negative experience values.
- Created an Application validation rule `Job_Must_Be_Open` to prevent new applications for closed jobs.
- Created a cross-object Formula Field `Meets_Experience` with Checkbox return type.
- Tested both validation rules and verified the formula results for all three Applications.

### Key Learning
Learned how Salesforce Validation Rules enforce data quality and how cross-object formula fields retrieve and compare values from related records.

### Screenshots

#### Screenshot 1 — Candidate Validation Rule
<img width="1920" height="1053" alt="Day04_Candidate_Validation_Rule" src="https://github.com/user-attachments/assets/e8a8c025-dbee-42b1-ae47-0bdce65f7dc9" />
Shows Experience_Not_Negative and its formula.

#### Screenshot 2 — Negative Experience Test
<img width="1920" height="821" alt="Day04_Negative_Experience_Test" src="https://github.com/user-attachments/assets/0fa8cf49-494a-4b28-8f65-7e3d0cb76f2d" />
Shows Salesforce rejecting the -2 experience value and displaying the error.

#### Screenshot 3 — Closed Job Validation Rule
<img width="1920" height="1049" alt="Day04_Closed_Job_Validation_Rule" src="https://github.com/user-attachments/assets/a1e204e8-dad6-4417-acf7-12d74fa6e65d" />
Shows Job_Must_Be_Open and its formula.

#### Screenshot 4 — Closed Job Test
<img width="1918" height="818" alt="Day04_Closed_Job_Test" src="https://github.com/user-attachments/assets/e0032058-c6ec-4309-bac4-58ae5d3dde92" />
Shows Salesforce blocking Sneha's new Application for Java Lead.

#### Screenshot 5 — Meets Experience Results
<img width="1920" height="1042" alt="Day04_Meets_Experience_Results" src="https://github.com/user-attachments/assets/9274c017-bbee-45f6-96ac-ac9f1c14a14f" />
Shows the three Application records and their TRUE/FALSE results.

### Bonus Learning
The `ISNEW()` function ensures that the closed-job validation rule blocks new Applications without preventing updates to existing Applications.

### Expected Results
- Priya Sharma: Meets Experience = TRUE
- Arjun Reddy: Meets Experience = TRUE
- Sneha Rao: Meets Experience = FALSE

---

## Day 5 — Recruiters and Hiring Managers

### What I Built
- Created a Hiring Manager user with the Standard User profile.
- Configured Field-Level Security on the Application Stage field to make it read-only for Standard Users.
- Created the TB Hiring Manager permission set with Read access to Job Opening, Candidate and Application.
- Created the TB Recruiter permission set with Read, Create and Edit access on all three objects and Edit Access to the Stage field.
- Tested both permission configurations by logging in as the Hiring Manager user.

### Key Learning
Learned how Field-Level Security controls access to individual fields and how Permission Sets provide additional permissions to selected users without creating multiple profiles.

### Screenshots

#### Screenshot 1 — Hiring Manager User
<img width="1920" height="1077" alt="Day05_Hiring_Manager_User" src="https://github.com/user-attachments/assets/641a1320-46b3-4821-a83a-b9dc5b436363" />
Shows the created user with Salesforce license and Standard User profile.

#### Screenshot 2 — Stage Field-Level Security
<img width="1920" height="1080" alt="Day05_Stage_Field-Level_Security" src="https://github.com/user-attachments/assets/955be967-372e-42a9-bac4-ec18c0ec6d92" />
Show Standard User with Visible and Read-Only selected.

#### Screenshot 3 — TB Hiring Manager Permission Set
<img width="40%" alt="Day05_TB_Hiring_Manager_Permission_Set1" src="https://github.com/user-attachments/assets/edfdf348-8dee-4d8f-943d-20d5e5433119" />
<img width="29%" height="902" alt="Day05_TB_Hiring_Manager_Permission_Set2" src="https://github.com/user-attachments/assets/a4f61226-aa53-4594-aabc-d48646489479" />
<img width="29%" height="906" alt="Day05_TB_Hiring_Manager_Permission_Set3" src="https://github.com/user-attachments/assets/b80bc089-91de-499b-a86c-279d479b3a89" />
Shows Read access for Job Opening, Candidate and Application.

#### Screenshot 4 — TB Recruiter Permission Set
<img width="40%" alt="Day05_TB_Recruiter_Permission_Set1" src="https://github.com/user-attachments/assets/b85d7e80-1f02-4626-b78d-4e3fd0fca90a" />
<img width="29%" alt="Day05_TB_Recruiter_Permission_Set2" src="https://github.com/user-attachments/assets/dc7cd5b9-dbfc-4abd-aec7-136494dc8817" />
<img width="29%" alt="Day05_TB_Recruiter_Permission_Set3" src="https://github.com/user-attachments/assets/0f2d2c29-872f-4b51-b23b-b9983e8e049e" />

Shows Read, Create and Edit object permissions and Edit Access for Stage.

#### Screenshot 5 — Real User Permission Test
<img width="45%" alt="Day05_Real_User_Permission_Test1" src="https://github.com/user-attachments/assets/9ecda2cb-4891-4aa0-996c-0fe3c0ec87b3" />
<img width="50%" alt="Day05_Real_User_Permission_Test2" src="https://github.com/user-attachments/assets/045c9bf1-b167-468d-bc5a-a185421b6738" />
Demonstrates Stage read-only under Hiring Manager permissions and editable when Recruiter permissions are added. 

### Bonus Learning
Permission Sets provide a flexible and scalable way to manage user access without maintaining many different profiles.

### Final Configuration
- TB Hiring Manager: Assigned
- TB Recruiter: Removed after testing
- Final user role: Hiring Manager

---

## Day 6 — Interview Reminders with Flow

### What I Built
- Created a Record-Triggered Flow on the Application object.
- Configured the Flow to run when an Application's Stage changes to Interview.
- Used Create Records to automatically create a Task.
- Configured the Task with Subject "Schedule interview", High priority, and the related Application.
- Assigned the Task to the Job Opening owner.
- Created a Date Formula Resource using `TODAY() + 2` to calculate the Task due date.
- Activated and tested the Interview Reminder Flow.

### Testing
- Changed Priya Sharma's Application Stage to Interview and verified that a High-priority Task was created.
- Saved the Application again without changes and verified that no duplicate Task was created.
- Debugged Arjun Reddy's Application, which remained at Applied, and verified that the Flow did not create a Task.

### Key Learning
Learned how Record-Triggered Flows automate business processes and how entry conditions prevent unnecessary or duplicate automation.

### Screenshots

#### Screenshot 1 — Flow Start Configuration
<img width="1920" height="1065" alt="Day06_Create_Task_Configuration" src="https://github.com/user-attachments/assets/93e8b054-cdf1-4e82-8d42-43ec3e6d8573" />
Shows Application object, created or updated trigger, Stage = Interview, and the updated-to-meet condition setting.

#### Screenshot 2 — Create Task Configuration
<img width="1920" height="1080" alt="Day06_Flow_Start_Configuration" src="https://github.com/user-attachments/assets/ddc5aafa-28b7-45b3-8052-92ca682fa84a" />
Shows Subject, Related To ID, Priority and Assigned To ID.

#### Screenshot 3 — Due Date Formula Resource
<img width="1920" height="922" alt="Day06_Due_Date_Formula_Resource" src="https://github.com/user-attachments/assets/4da3fcd8-8ba5-421c-bb23-658f49a99748" />
Shows the Date resource and TODAY() + 2 formula.

#### Screenshot 4 — Activated Flow
<img width="1899" height="849" alt="Day06_Activated_Flow_Layout" src="https://github.com/user-attachments/assets/4d0c4ce2-262a-4bfb-b6ea-5c7beedf1b8b" />
Shows the Interview Reminder Flow with Start and Create Records elements.

#### Screenshot 5 — Successful Task Creation
<img width="1920" height="845" alt="Day06_Successful_Task_Creation" src="https://github.com/user-attachments/assets/ba1df2f0-4128-4f9d-a45e-60acaece9476" />
Shows the generated Schedule interview Task under Priya's Application Activity timeline.

### Bonus Learning
The Flow does not create a Task for Arjun because his Application does not meet the Stage = Interview entry condition.

#### Screenshot 6 — Debug Arjun's Application Test
<img width="1290" height="974" alt="Day06_Debug_Arjun&#39;s_Application" src="https://github.com/user-attachments/assets/9a40ee06-0464-4dab-a854-34f8a01b0353" />
Arjun's Application does not meet the Flow's Stage = Interview entry condition, so the Flow does not proceed to Create Records and no reminder Task is created.

---

## Day 7 — Import Day: Your First Apex

### What I Built
- Enabled and opened Salesforce Developer Console.
- Executed my first Apex code using Execute Anonymous.
- Attempted to insert three Candidate records.
- Experienced an intentional failure caused by the Day 4 Candidate Validation Rule.
- Replaced all-or-none DML with `Database.insert(people, false)`.
- Used `Database.SaveResult` to identify failed records.
- Created Applications for the two successfully inserted Candidates.
- Manually added Kiran Kumar with the corrected experience value of 1 year.

### Key Learning
Learned the difference between all-or-none DML and partial-success DML in Salesforce Apex.

### Technical Concepts
- Apex Lists
- DML Insert
- Database.insert(records, false)
- Database.SaveResult
- System.debug()
- Record IDs and relationship references

### Final Results
- Rahul Verma: Inserted successfully
- Anita Das: Inserted successfully
- Kiran Kumar: Rejected initially because of negative experience
- Two Applications created for Salesforce Developer
- Kiran subsequently added manually with corrected experience

### Screenshots

#### Screenshot 1 — Initial Apex Code
<img width="1905" height="877" alt="Day07_Initial_Apex_Code" src="https://github.com/user-attachments/assets/7baf4125-8d2c-4c12-99d6-b14f5f65b147" />
Shows the three Candidate records and insert people; before execution.

#### Screenshot 2 — Initial Failure
<img width="1901" height="805" alt="Day07_Initial_Failure" src="https://github.com/user-attachments/assets/1729edf5-aaf5-474d-bbc2-6e18d1e202e1" />
Shows the validation error caused by Kiran's negative experience.

#### Screenshot 3 — Corrected Apex Code
<img width="1901" height="876" alt="Day07_Corrected_Apex_Code" src="https://github.com/user-attachments/assets/e9fb351f-2176-4525-afa9-9029ab0f3532" />
Shows Database.insert(people, false) and the Application creation logic.

#### Screenshot 4 — Partial Success Execution Log
<img width="47%" alt="Day07_Partial_Success_Execution_Log1" src="https://github.com/user-attachments/assets/735b42da-348d-41f9-a300-924a497b0ab0" />
<img width="49%" alt="Day07_Partial_Success_Execution_Log2" src="https://github.com/user-attachments/assets/3ced6f70-df41-4849-8f0b-d2f5f64b0fe5" />
Shows Kiran's error and 2 applications created.

#### Screenshot 5 — Final Data Verification
<img width="1920" height="617" alt="Day07_Final_Data_Verification" src="https://github.com/user-attachments/assets/c884d991-eb92-4cca-b22b-a9b5393b1e98" />
Shows the two new Applications associated with Salesforce Developer and the Applicant Count of 3. 

#### Screenshot 6
<img width="1920" height="776" alt="Day07_Kiran&#39;s_Corrected_Candidate_Record" src="https://github.com/user-attachments/assets/19c2f092-d739-43aa-807f-e6ee1c469933" />
Shows Kiran's corrected Candidate record created manually.

### Incident Note
1. **What failed:** The initial Apex bulk insert failed because Kiran Kumar's negative experience violated the Candidate Validation Rule.
2. **Why nothing was saved:** The standard insert statement used all-or-none DML, so Salesforce rolled back the entire transaction when one record failed.
3. **What I changed:** Replaced the standard insert with `Database.insert(people, false)`, captured individual SaveResult errors, and created Applications only for successfully inserted Candidates.

---

## Day 8 — Duplicate Candidates

### What I Built
- Created a temporary duplicate Candidate record named Priya S using Priya Sharma's email in uppercase.
- Created a reusable Apex class named `CandidateDuplicates`.
- Implemented `byEmail()` to group Candidate records by normalized email addresses.
- Implemented `duplicateEmails()` to identify email addresses associated with multiple Candidate records.
- Executed the Apex class using Developer Console and Execute Anonymous.
- Verified that the duplicate email appeared once in the debug output.
- Deleted the temporary duplicate Candidate record after testing.

### Key Apex Concepts
- Lists: Store collections of Candidate records.
- Sets: Store unique email addresses.
- Maps: Group Candidate records using email addresses as keys.
- `trim()`: Removes leading and trailing whitespace.
- `toLowerCase()`: Normalizes email capitalization.
- `String.isBlank()`: Skips empty or blank email values.

### Screenshots

#### Screenshot 1 — Duplicate Candidate Created
<img width="1920" height="743" alt="Day08_Duplicate_Candidate_Created" src="https://github.com/user-attachments/assets/fffe2665-7e0a-44f9-8471-017d6037e78d" />
Shows Priya S and the uppercase email address.

#### Screenshot 2 — CandidateDuplicates Apex Class
<img width="1920" height="1008" alt="Day08_CandidateDuplicates_Apex_Class" src="https://github.com/user-attachments/assets/05476992-d642-4024-9081-7dc85d9ff714" />
Shows the saved class containing byEmail() and duplicateEmails().

#### Screenshot 3 — Execute Anonymous Code
<img width="1920" height="1008" alt="Day08_CandidateDuplicates_Apex_Class" src="https://github.com/user-attachments/assets/7da355d5-9b50-41d4-abe4-e397bbbae0eb" />
Shows the Candidate SOQL query and method invocation.

#### Screenshot 4 — Duplicate Detection Result
<img width="1920" height="974" alt="Day08_Duplicate_Detection_Result" src="https://github.com/user-attachments/assets/f1db8ac4-9783-4ed7-8255-019bd5ac6c64" />
Shows the duplicate email appearing once in the debug log.

#### Screenshot 5 — Cleanup Verification
<img width="1920" height="744" alt="Day08_Cleanup_Verification" src="https://github.com/user-attachments/assets/76a8fb5b-c9bb-48f0-beaf-1ee324cc2060" />
Shows that Priya S has been deleted and Priya Sharma remains.

### Biggest Learning
Learned how Lists, Sets and Maps work together in Apex to group records and identify duplicate email addresses, even when email formatting differs.

### Cleanup
Deleted the temporary Priya S record after completing the duplicate detection exercise.

---

## Day 9 — Questions the Client Asks

### What I Practised
- Used Salesforce Developer Console Query Editor to execute SOQL queries.
- Retrieved open Job Openings with zero applicants.
- Queried Applications in the Interview stage.
- Traversed relationships from Application to Candidate, Job Opening and Client Account.
- Used a parent-to-child relationship subquery to retrieve Applications for each Job Opening.
- Used AggregateResult, COUNT() and GROUP BY to count Applications by Stage.
- Practised SOQL bind variables using a Decimal Apex variable.

### Key SOQL Concepts
- WHERE filters
- Child-to-parent relationship queries using `__r`
- Parent-to-child relationship subqueries
- Aggregate queries
- COUNT()
- GROUP BY
- SOQL bind variables using `:`

### Screenshots

#### Screenshot 1 — Open Jobs with Zero Applicants
<img width="1920" height="801" alt="Day09_Open_Jobs_with_Zero_Applicants" src="https://github.com/user-attachments/assets/28085ab0-b0bf-4e73-aec0-4ae639f9b6ce" />
Shows the first SOQL query and its results.

#### Screenshot 2 — Interview Applications
<img width="1920" height="803" alt="Day09_Interview_Applications" src="https://github.com/user-attachments/assets/988e238f-8118-47ef-afcc-a1e5dd45b393" />
Shows the child-to-parent relationship query and returned Candidate, Job Opening and Client fields.

#### Screenshot 3 — Parent-to-Child Query
<img width="1920" height="801" alt="Day09_Parent-to-Child_Query" src="https://github.com/user-attachments/assets/df8b8f0a-0f57-4eaf-ae31-0919cce91389" />
Shows the Job Opening query with the Applications subquery.

#### Screenshot 4 — Application Counts by Stage
<img width="1920" height="781" alt="Day09_Application_Counts_by_Stage" src="https://github.com/user-attachments/assets/dfe90515-242f-475f-b919-4494daca0e9a" />
Shows the Apex aggregate query and debug output.

#### Screenshot 5 — Bonus — Bind Variable
<img width="1918" height="783" alt="Day09_Bonus_Bind_Variable" src="https://github.com/user-attachments/assets/714e563a-7faf-437b-9d31-8baeaf4ce916" />
Shows the minYears variable, SOQL query and execution result.

### Biggest Learning
Understood the difference between child-to-parent and parent-to-child SOQL queries and how aggregate queries can answer business reporting questions efficiently.

### Bonus Challenge
Used a bind variable named `minYears` to retrieve Candidates with at least two years of experience.

### Business Value
SOQL helps recruiters and Salesforce administrators retrieve actionable recruitment information without manually opening individual records.

---

## Day 10 — The Client Sends the Sheet Again

**Topic:** Apex DML — Insert, Update, Upsert, Delete and Undelete

### What I learned
- Configured Candidate Email as an External ID.
- Used `Database.upsert()` to update existing candidates and insert new candidates.
- Used `Database.UpsertResult` to inspect individual operation outcomes.
- Updated multiple Application records using one SOQL query, a loop and one DML statement.
- Used `delete` and `undelete` to understand Salesforce record recovery.
- Used `ALL ROWS` to query deleted records.

### Practical work
- Updated Rahul Verma's experience from 2 to 2.5 years.
- Created Meena Iyer through upsert.
- Moved matching QA Engineer Applications from Applied to Screening.
- Deleted and restored Meena Iyer.

### Screenshots

#### Screenshot 1 — External ID Setting
<img width="1920" height="1064" alt="Day10_External_ID_Setting" src="https://github.com/user-attachments/assets/469760fc-fbe9-485f-84a1-8d68a09394f2" />
Candidate Email field showing External ID enabled.

#### Screenshot 2 — Upsert Candidate Result
<img width="1920" height="945" alt="Day10_Upsert_Candidate_Result" src="https://github.com/user-attachments/assets/23102301-7855-476d-bedc-bdb618a1fa75" />
Developer Console Debug output showing Rahul updated and Meena created.

#### Screenshot 3 — Update Application Status
<img width="1920" height="942" alt="Day10_Update_Application_Status" src="https://github.com/user-attachments/assets/d3698b68-6d46-4dbb-9e4f-26a3d180f0da" />
Debug output showing the number of QA Engineer Applications moved to Screening.

#### Screenshot 4 — Candidate Delete and Undelete
<img width="49%" alt="Day10_Delete_Candidate" src="https://github.com/user-attachments/assets/0f35702f-ea36-4b49-8eb8-2221ffab8d02" />
<img width="47%" alt="Day10_Candidate_Undelete" src="https://github.com/user-attachments/assets/62d66114-1350-44f5-84fd-533c3254dc8d" />
Execution logs showing Meena deleted and then restored.

#### Screenshot 5 — Bonus Duplicate External ID Error
<img width="1920" height="939" alt="Day10_Delete_Candidate" src="https://github.com/user-attachments/assets/2c0acb10-c74f-4f46-8264-8c171d7db1ab" />
Debug output showing the duplicate external ID error, if you complete the bonus.

### Key takeaway
Upsert is useful when importing recurring client spreadsheets because it can update existing records and insert new records using an External ID.

---

## Day 11 — Hitting the Limits

**Topic:** Salesforce Governor Limits and Apex Bulkification

### What I learned
- Understood Salesforce Governor Limits and the synchronous SOQL query limit.
- Created a bulk test dataset containing 150 Candidates and 150 Applications.
- Experienced a SOQL query limit exception by executing a query inside a loop.
- Fixed the problem using relationship queries.
- Practised using `Set<Id>` and `Map<Id, Candidate__c>` for bulk-safe processing.

### Practical work
- Created a Bulk Test Job for Orbit Fintech.
- Inserted 150 Candidate records.
- Inserted 150 Application records.
- Reproduced the `Too many SOQL queries: 101` error.
- Rewrote the report to retrieve Candidate experience through a relationship query.
- Completed the bonus Set and Map implementation.

### Screenshots

#### Screenshot 1 — Bulk Test Job record
<img width="1920" height="1030" alt="Day11_Load_Bulk_Test_Job_Records" src="https://github.com/user-attachments/assets/7d3ddc74-ad6a-44ce-bce4-37920ffd9c6d" />
Shows Bulk Test Job record - Job Opening created

#### Screenshot 2 — Bulk Test Candidates list
<img width="1920" height="1041" alt="Day11_150_Test_Candidates_List" src="https://github.com/user-attachments/assets/05cb91bb-3b0d-41f7-b5df-d4063847f4f4" />
Shows 150 Test Candidates loaded

#### Screenshot 3 — Bulk Test Applications list
<img width="1920" height="1040" alt="Day11_Test_Applications_List" src="https://github.com/user-attachments/assets/5f98c8b0-a32d-4daa-b60f-1b117eeac8ff" />
Shows 150 Test Applications loaded

#### Screenshot 4 — Bad code execution log
<img width="1920" height="823" alt="Day11_Bad_Code_Execution_Log" src="https://github.com/user-attachments/assets/1d71eb2c-53f9-4417-b4cd-31069c3e4b83" />
Shows Bad code execution log - Governor limit exception

#### Screenshot 5 — Fixed code execution log
<img width="1920" height="817" alt="Day11_Fixed_Code_Execution_Log" src="https://github.com/user-attachments/assets/3c5b7bf8-5cb3-4ba9-a12a-d393e6f6fef2" />
Shows Fixed code execution log - Relationship query succeeds

#### Screenshot 6 — Bonus code execution log
<img width="1920" height="998" alt="Day11_Bonus-Use_Set_and_Map_Code_Log" src="https://github.com/user-attachments/assets/43060959-f8ee-4b02-9c25-43df5bf0a6e6" />
Shows Bonus code execution log - Set and Map solution works

### Key takeaway
Never put SOQL queries or DML statements inside loops. Bulkify Apex code to process many records efficiently and stay within Salesforce Governor Limits.

---

## Day 12 — Your First Trigger

**Topic:** Apex Triggers and Trigger Handler Pattern

### What I learned
- Created my first Apex Trigger on Application__c.
- Created a separate ApplicationTriggerHandler class.
- Used `before insert` to prevent duplicate Applications.
- Used Sets to identify duplicate Candidate and Job Opening combinations.
- Used `after update` to automatically close a Job Opening when an Application moves to Hired.
- Used `Trigger.oldMap` to detect changes in Application Stage.
- Applied bulk-safe Apex practices by keeping SOQL queries and DML operations outside loops.

### Practical work
- Built `ApplicationTriggerHandler`.
- Built `ApplicationTrigger`.
- Blocked duplicate Applications for the same Candidate and Job Opening.
- Automatically closed Salesforce Developer when Priya's Application moved to Hired.

### Screenshots

#### Screenshot 1 — Handler Class
<img width="1920" height="1023" alt="Day12_Handler_Class" src="https://github.com/user-attachments/assets/a5c84b10-5195-4d32-890e-45f5d00420d4" />
Shows ApplicationTriggerHandler with both methods

#### Screenshot 2 — Apex Trigger
<img width="1920" height="821" alt="Day12_Apex_Trigger" src="https://github.com/user-attachments/assets/4add8cda-44c8-4542-a6fd-c62269a1296b" />
Shows ApplicationTrigger with before insert and after update.

#### Screenshot 3 — Duplicate Prevention
<img width="1920" height="836" alt="Day12_Duplicate_Prevention" src="https://github.com/user-attachments/assets/c41c8f39-566e-4d80-83d1-e8de87a4f67d" />
Shows the custom duplicate Application error.

#### Screenshot 4 — Automatic Closure
<img width="1899" height="826" alt="Day12_Automatic_Closure" src="https://github.com/user-attachments/assets/014a5353-6398-4d5d-9480-fae122f57645" />
Shows Salesforce Developer with Status = Closed.

### Bonus Challenge Q&A

**Question 1:** Why does the trigger contain no business logic itself and only call the handler?  
**Answer:** Separating trigger event handling from business logic makes the code easier to maintain, reuse, test, and extend.

**Question 2:** Why does closeFilledJobs() compare the new Stage with oldMap?  
**Answer:** It ensures the Job Opening is closed only when an Application transitions into Hired, rather than every time an already-Hired Application is updated.

### Key takeaway
A well-designed Apex Trigger delegates business logic to a handler class, keeps processing bulk-safe, and automates business rules consistently.

---

## Day 13 — Prove It Works: Test Classes

**Topic:** Apex Unit Testing, Test Data, Assertions and Bulk Testing

### What I learned
- Created an Apex test class using `@IsTest`.
- Used `@TestSetup` to create reusable test data.
- Used assertions to verify trigger behavior.
- Tested duplicate Application prevention.
- Tested automatic Job Opening closure when an Application moves to Hired.
- Tested bulk processing with 200 Applications.
- Inspected Apex code coverage.

### Practical work
Created `ApplicationTriggerTest` with three test methods:

1. `blocksASecondApplicationForTheSameJob`
2. `hiringClosesTheJob`
3. `handles200ApplicationsAtOnce`

### Screenshots

#### Screenshot 1 — Test Class
<img width="1920" height="1079" alt="Day13_ApplicationTriggerTest_Class" src="https://github.com/user-attachments/assets/d580fdd7-29c8-4d51-aeee-55310ff024d7" />
Shows ApplicationTriggerTest with all three test methods.

#### Screenshot 2 — Test Results
<img width="1920" height="209" alt="Day13_Successful_Test_Results" src="https://github.com/user-attachments/assets/d212df1e-959b-4d34-a2ba-30e194696359" />
All three test methods passing after restoring the original code.

#### Screenshot 3 — Code Coverage
<img width="49%" src="https://github.com/user-attachments/assets/7f366051-3429-4f1b-8228-122aad8a235a" />
<img width="49%" src="https://github.com/user-attachments/assets/9ad1c7e5-c540-4c68-94ad-36b380c42fa4" />
Shows the Coverage information for ApplicationTrigger and ApplicationTriggerHandler.

#### Screenshot 4 — Intentional Failure Test (Bonus)
<img width="1920" height="1035" alt="Day13_Bonus_Intentional_Failure_Test" src="https://github.com/user-attachments/assets/c35e3b02-7ab4-4a6c-a94f-7118b95e762b" />
Shows the hiring test failing after changing Hired to Offered.

### Key takeaway
Apex test classes prove that business logic works as expected. Good tests cover individual business rules, verify outcomes with assertions, and test bulk operations.

---

## Day 14 — Break-Fix Lab: The Bulk Hire

**Topic:** Apex Bulkification, Governor Limits and Regression Testing

### What I learned
- Investigated a Governor Limit failure caused by SOQL and DML inside a loop.
- Reproduced the failure using 150 Load Test Applications.
- Identified the two problems in the inefficient trigger handler.
- Restored bulk-safe Set and List processing.
- Created a regression test named `hiring150AtOnceClosesTheJob`.
- Verified that 150 Applications can move to Hired in a single update.
- Ran all four Apex test methods successfully.

### Screenshots

#### Screenshot 1 — Faulty Code
<img width="1920" height="814" alt="Day14_Intentionally_Faulty_Code" src="https://github.com/user-attachments/assets/fbba4b9f-05e0-4bf0-a5fa-02fc8f9a9698" />
Shows the teammate's inefficient closeFilledJobs() method.

#### Screenshot 2 — Governor Limit Error
<img width="1920" height="669" alt="Day14_Governor_Limit_Error" src="https://github.com/user-attachments/assets/d3541a9e-ff97-47d2-a10f-6918604eb15d" />
Shows the failed bulk update and error.

#### Screenshot 3 — Fixed Handler
<img width="1914" height="1005" alt="Day14_Fixed_Handler_Method" src="https://github.com/user-attachments/assets/0b14cc89-d7b0-4202-aab1-742d842e461a" />
Shows the restored bulk-safe closeFilledJobs() method.

#### Screenshot 4 — Four Passing Tests
<img width="1920" height="1034" alt="Day14_Four_Methods_Passing_Tests" src="https://github.com/user-attachments/assets/1b0c2d12-c41a-462b-9bc4-bb379b12d2f7" />
Shows all four methods passing.

#### Screenshot 5 — Successful Bulk Update
<img width="1533" height="904" alt="Day14_Successful_Bulk_Update" src="https://github.com/user-attachments/assets/c0b7282b-4ca3-4be9-a805-aed6082bc026" />
Shows the successful update of 150 Applications.

### Bonus Challenge — Write the Incident Note

**TalentBridge Production Incident — Bulk Hiring**

**What failed:** Updating 150 Applications to Hired caused a Salesforce Governor Limit exception.

**Root cause:** SOQL queries and DML updates were executed inside a loop, consuming excessive transaction resources.

**Prevention:** Replaced the inefficient logic with bulk-safe Set/List processing and added `hiring150AtOnceClosesTheJob` as a regression test.

### Key takeaway
Apex code that works for one record may fail in bulk operations. Always design triggers for bulk processing and add regression tests for real-world scenarios.

---

## Day 15 — Each Client Sees Only Its Own Jobs

**Topic:** Salesforce Record-Level Security, Org-Wide Defaults and Apex Managed Sharing

### What I implemented
- Changed Job Opening's Organization-Wide Default to Private.
- Verified Application is Controlled by Parent.
- Created the custom Apex Sharing Reason `Hiring_Manager`.
- Added `Hiring_Manager__c` as a Lookup(User) field on Account.
- Assigned the Nimbus Software Hiring Manager.
- Created the `JobSharing` Apex class using `with sharing`.
- Shared Nimbus Job Openings with its Hiring Manager using `Job_Opening__Share`.
- Verified the record-sharing configuration.

### Screenshots

#### Screenshot 1 — OWD Settings
<img width="1920" height="878" alt="Day15_OWD_Settings" src="https://github.com/user-attachments/assets/31fa40e6-b6fd-4017-aef5-81f3dad0c2fe" />  
Shows Job Opening Default Internal Access = Private

#### Screenshot 2 — Apex Sharing Reason
<img width="1920" height="618" alt="Day15_Apex_Sharing_Reason" src="https://github.com/user-attachments/assets/3065e878-453a-44f9-af3b-e9a4b9103c64" />  
Shows Apex Sharing Reason on Hiring Manager / Hiring_Manager

#### Screenshot 3 — Account Configuration
<img width="49%" alt="Day15_Account_Configuration1" src="https://github.com/user-attachments/assets/7e9192fa-4c1a-405a-aefc-30bedcd39207" />
<img width="49%" alt="Day15_Account_Configuration2" src="https://github.com/user-attachments/assets/0bc2fe22-6c40-4542-b431-730cc234146d" />  
Shows Nimbus Hiring Manager populated and Orbit blank

#### Screenshot 4 — Apex Class
<img width="1920" height="956" alt="Day15_Job_Sharing_Apex_Class" src="https://github.com/user-attachments/assets/5dc6af3e-1c21-431e-8ad4-c72b27f4b748" /> 
Shows JobSharing code showing with sharing

#### Screenshot 5 — Sharing Verification
<img width="49%" alt="Day15_Job_Sharing_Verification1" src="https://github.com/user-attachments/assets/2c15158f-de91-4b80-b4b3-2009d6a927f3" />
<img width="49%" alt="Day15_Job_Sharing_Verification2" src="https://github.com/user-attachments/assets/fb776a9b-5ff1-4349-9a0e-fcde27c29ec4" />  
Shows Job_Opening__Share records and the Hiring Manager's access verification

### Key concepts
- Org-Wide Defaults establish the baseline record-access level.
- Apex Managed Sharing grants record access programmatically.
- Custom Sharing Reasons identify why a record was shared.
- `with sharing` respects record-level sharing rules.
- `without sharing` bypasses record-level sharing enforcement.

### Key takeaway
Salesforce security is layered. Start with restrictive default access, then grant only the additional record access required by the business.

---

## Day 16 — When Things Go Wrong

**Topic:** Apex Exception Handling, Custom Exceptions and Error Logging

### What I implemented
- Created the custom `Error_Log__c` object.
- Configured Source, Severity and Message fields.
- Created the `ApplicationException` custom exception class.
- Created the `Logger` class to save technical errors.
- Created the `StageService` class to manage Application stages.
- Tested invalid stage handling using `Interviewing`.
- Simulated a failed DML update using a deleted Load Test Application.
- Verified that the technical exception was saved in Error Logs.

### Screenshots

#### Screenshot 1 — Error Log Object
<img width="1920" height="782" alt="Day16_Error_Log_Object" src="https://github.com/user-attachments/assets/06306e2c-0917-41d1-8d5c-edee0c2e97a5" />
Shows the Error Log object and its fields.

#### Screenshot 2 — Apex Classes
<img width="32%" alt="Day16_ApplicationException_Apex_Class" src="https://github.com/user-attachments/assets/63c5f95e-506a-45c3-9865-b3b6f4063244" />
<img width="34%" height="894" alt="Day16_Logger_Apex_Class" src="https://github.com/user-attachments/assets/a7e26aca-add3-4d97-8a68-85f7e267cef9" />
<img width="30%" alt="Day16_StageService_Apex_Class" src="https://github.com/user-attachments/assets/6090d8be-1296-4286-a93e-9510ac301818" />
Shows ApplicationException, Logger, and StageService in Developer Console.

#### Screenshot 3 — Invalid Stage
<img width="1920" height="852" alt="Day16_Invalid_Stage" src="https://github.com/user-attachments/assets/3f15690b-20d1-4256-a6b2-3c143b1fd6cf" />
Shows the Unknown stage: Interviewing debug message.

#### Screenshot 4 — Failed Save Tests
<img width="30%" alt="Day16_Failed_Save_Test1" src="https://github.com/user-attachments/assets/0f68085c-3773-46ba-b278-e023d0dcde3c" />
<img width="32%" alt="Day16_Failed_Save_Test2" src="https://github.com/user-attachments/assets/952ea3ab-5596-4221-9c29-3c16044b77fc" />
<img width="37%" alt="Day16_Failed_Save_Test3" src="https://github.com/user-attachments/assets/aa9b86e7-9851-41b3-af2f-1889d56f501c" />
Shows the stored exception message and stack trace.

#### Screenshot 5 — Error Log Record
<img width="1920" height="870" alt="Day16_Error_Log_Record" src="https://github.com/user-attachments/assets/c57b1314-f703-4e68-b69e-cdb7125ea0c1" />
Shows the Source, Severity and Message fields.

### Key concepts
- Custom exceptions provide meaningful business-rule error messages.
- Try-catch blocks handle expected runtime failures.
- DML exceptions identify database operation failures.
- Error logging stores technical information for developers.
- `with sharing` and `without sharing` control record-level sharing behavior.

### Bonus Challenge Q&A

**Question 1:** Why is Logger declared without sharing?  
**Answer:** Because the logging operation should not depend on whether the current user has record-level access to Error Log records. This helps ensure internal diagnostic records can be created consistently.  

**Question 2:** Why does the log survive here?  
**Answer:** Because the DmlException is caught and not rethrown. The transaction can continue, and the subsequent Error Log insert can commit.  
If an uncaught exception later causes the transaction to roll back, the Error Log insert will also be rolled back. without sharing does not protect it from transaction rollback.

### Key takeaway
Good error handling means giving users understandable messages while preserving technical details for developers. Never swallow errors silently.

---

## Day 17 — Settings the Client Can Change

**Topic:** Custom Metadata Types and Configurable Business Rules

### What I implemented
- Created the `Recruiting_Setting__mdt` Custom Metadata Type.
- Added `Max_Active_Applications__c` and `Stale_After_Days__c`.
- Created the Default configuration record.
- Built the `RecruitingSettings` Apex class with caching and fallback defaults.
- Added `limitActiveApplications()` to `ApplicationTriggerHandler`.
- Integrated the validation into the Application before-insert trigger.
- Tested the active Application limit using the Admin Consultant Job Opening.

### Business scenario
With the configured limit set to 1, Arjun's second active Application was blocked.
After changing the Custom Metadata setting to 2, the same Application was allowed without changing Apex code.

### Screenshots

#### Screenshot 1 — Custom Metadata Type
<img width="1920" height="979" alt="Day17_Custom_Metadata_Type" src="https://github.com/user-attachments/assets/24e2513a-8edf-4c57-a400-50d575159abd" />
Shows Recruiting Setting with its two fields

#### Screenshot 2 — Default Record
<img width="1920" height="697" alt="Day17_Default_Record" src="https://github.com/user-attachments/assets/db618e78-4edb-430a-84e8-e1f4e0e1f65f" />
Shows Max Active Applications = 1 and Stale After Days = 14

#### Screenshot 3 — Apex Classes
<img width="49%" alt="Day17_Apex_Classes1" src="https://github.com/user-attachments/assets/4591eac9-bf9d-46c4-9646-6d5e1c5a77bb" />
<img width="44%" alt="Day17_Apex_Classes2" src="https://github.com/user-attachments/assets/6719bede-5cbf-4f84-9f5f-8487763b699f" />

Shows RecruitingSettings and its fallback logic

#### Screenshot 4 — Trigger Handler
<img width="1920" height="818" alt="Day17_Trigger Handler" src="https://github.com/user-attachments/assets/6247a90d-ae77-40b4-9009-f6cb0fe4e386" />
Shows limitActiveApplications() and its Trigger integration

#### Screenshot 5 — Business Test
<img width="48%" alt="Day17_Business_Test1" src="https://github.com/user-attachments/assets/7580561d-21ff-485e-bf2c-7c56efa3af9f" />
<img width="49%" alt="Day17_Business_Test2" src="https://github.com/user-attachments/assets/105aeb9e-a555-48f1-ae35-d4ff30fe77b0" />  
Shows Arjun blocked at limit 1, then Allowed at limit 2

### Key concepts
- Custom Metadata Types
- Configuration-driven Apex
- Safe fallback defaults
- Aggregate SOQL queries
- Bulk trigger processing
- `addError()` for business-rule validation

### Bonus Challenge Q&A

**Question :** Why is the Default record a better place for this number than a Custom Setting or a constant in the class?  
**Answer:** Custom Metadata separates business configuration from Apex logic. Its records can be deployed between environments along with the application metadata, so production configuration can be managed consistently without editing the Apex class.

### Key takeaway
Custom Metadata allows business rules to evolve without requiring developers to modify and redeploy Apex code for every configuration change.

---

## Day 18 — Work in the Background

**Topic:** Queueable Apex and Asynchronous Processing

### What I implemented
- Created the `Profile_Score__c` field on Candidate.
- Built the `CandidateScoringJob` class implementing Queueable.
- Implemented a profile completeness scoring algorithm.
- Manually executed the Queueable job using `System.enqueueJob()`.
- Monitored the job through Setup → Apex Jobs.
- Created or integrated the Candidate after-insert trigger.
- Automated profile scoring whenever a new Candidate is created.
- Created and executed `CandidateScoringJobTest`.

### Profile scoring rules

| Criterion | Points |
|---|---:|
| Email available | 25 |
| Phone available | 25 |
| Experience greater than zero | 25 |
| At least one Application | 25 |
| **Maximum** | **100** |

### Screenshots

#### Screenshot 1 — Profile Score Field
<img width="1920" height="988" alt="Day18_Profile_Score_Field" src="https://github.com/user-attachments/assets/eefd25ee-3d5b-429e-bb98-4417469fedff" />
Candidate → Profile Score field configuration showing Number(3,0).

#### Screenshot 2 — Queueable Apex Class
<img width="1920" height="992" alt="Day18_Queueable_Apex_Class" src="https://github.com/user-attachments/assets/65b2cee8-a580-477f-bb6f-d928a4883ab0" />
CandidateScoringJob code showing implements Queueable.

#### Screenshot 3 — Manual Execution	
<img width="1920" height="933" alt="Day18_Manual_Execution" src="https://github.com/user-attachments/assets/47253770-d167-468e-9ebf-e32fc20b2784" />
Execute Anonymous code showing System.enqueueJob() and returned job ID.

#### Screenshot 4 — Apex Jobs Status	
<img width="1920" height="712" alt="Day18_Apex_Jobs_Status" src="https://github.com/user-attachments/assets/1d43f9b5-097a-45bc-94da-2320ad707318" />
Shows the CandidateScoringJob with Completed status.

#### Screenshot 5 — Automatic Scoring	Test
<img width="1920" height="835" alt="Day18_Automatic_Scoring_Test" src="https://github.com/user-attachments/assets/c93914d3-e62e-454b-935b-fd6050624302" />
Shows Day18 Queue Test Candidate showing Profile Score = 75.

### Key concepts
- Queueable Apex
- Asynchronous processing
- `System.enqueueJob()`
- `QueueableContext`
- Trigger integration
- `Test.startTest()` and `Test.stopTest()`

### Bonus Challenge Q&A

**Question 1:** Why does the trigger run only after insert, not after update?   
**Answer:** The Candidate trigger runs only after insert because the business requirement is to calculate the Profile Score when a new Candidate is created.
The after insert event ensures that the Candidate record has been saved and Salesforce has assigned its record ID before the Queueable job is submitted.
We don't need to enqueue another scoring job every time the Candidate record is updated.

**Question 2:** What would happen if the job's own update people fired the trigger again?  
**Answer:** If the trigger also ran after update and enqueued the same Queueable job, the following cycle could occur:
1. Candidate is inserted.
2. Trigger queues CandidateScoringJob.
3. Queueable calculates the score and updates Candidate.
4. An after update trigger runs.
5. It queues another scoring job.
6. That job updates Candidate again.  

The process repeats, potentially creating an unnecessary chain of jobs.  
This can waste Salesforce asynchronous processing limits and cause repeated processing.  
**Solution**: Run the scoring trigger only after insert, as the Queueable job's update to Profile_Score__c does not fire an after-insert trigger.

**Question 3:** Write a test that proves the score: enqueue between Test.startTest() and Test.stopTest().  
**Answer:** The following test verifies that a newly inserted Candidate receives the expected Profile Score after the Queueable job executes.  
**Test Class: `CandidateScoringJobTest`**  
<img width="1920" height="936" alt="Day18_CandidateScoringJobTest" src="https://github.com/user-attachments/assets/3addf573-0264-41f8-b4ac-65d7874cda1c" />  

### Test Result

| Profile completeness criterion | Points |
|---|---:|
| Email provided | 25 |
| Phone provided | 25 |
| Experience greater than zero | 25 |
| At least one Application | 0 |
| **Expected Profile Score** | **75** |

**Why does the test pass?**

- `Test.startTest()` establishes the test execution context.
- Inserting the Candidate fires the after-insert trigger.
- The trigger enqueues the Queueable scoring job.
- `Test.stopTest()` executes the queued asynchronous job before the test continues.
- The test queries the updated Candidate record.
- `System.assertEquals()` verifies that the calculated score is 75.

### Key takeaway
Queueable Apex allows time-consuming business processes to run in the background, improving the user experience while keeping business logic organized and scalable.

---

## Day 19 — The Night Shift

**Topic:** Batch Apex and Scheduled Apex

### What I implemented
- Created the `Is_Stale__c` Checkbox field on Application.
- Created the `StaleApplicationBatch` Apex class.
- Implemented `Database.Batchable<Application__c>`.
- Implemented `Schedulable` to automate batch execution.
- Used the Day 17 Custom Metadata setting `Stale_After_Days__c`.
- Queried active Applications based on their LastModifiedDate.
- Excluded Hired and Rejected Applications.
- Updated eligible Applications with `Is_Stale__c = true`.
- Executed the batch manually and verified the results.
- Scheduled the batch to run every night at 2 AM.

### Stale Application criteria
An Application is eligible when:
- Its Stage is neither Hired nor Rejected.
- Its Is Stale checkbox is false.
- Its LastModifiedDate is older than the configured stale period.

### Screenshots

#### Screenshot 1 — Is Stale Field  
<img width="1920" height="941" alt="Day19_Is_Stale_Field" src="https://github.com/user-attachments/assets/118f470f-e869-45e9-9abb-ccf1de2e9b07" />
Shows Application → Fields & Relationships → Is Stale Checkbox.

#### Screenshot 2 — Batch Apex Class  
<img width="1920" height="988" alt="Day19_Batch_Apex_Class" src="https://github.com/user-attachments/assets/d8f66cbc-19df-4c47-ae3b-f486767ff8d7" />
Shows StaleApplicationBatch showing start, execute, finish and scheduled execute methods.

#### Screenshot 3 — Batch Execution  
<img width="1920" height="988" alt="Day19_Batch_Execution" src="https://github.com/user-attachments/assets/8b32300b-292d-4382-a42b-dfa4127420a5" />
Shows Developer Console Execute Anonymous code and batch job ID.

#### Screenshot 4 — Apex Jobs Status 
<img width="1920" height="788" alt="Day19_Apex_Jobs_Completed_Scheduled" src="https://github.com/user-attachments/assets/74ac9cd8-afd8-408d-b7b5-21f7089f0a7b" />
Shows StaleApplicationBatch with Completed status and Scheduled Jobs on Nightly stale check with its next scheduled run time.

#### Screenshot 5 — Is_Stale__c_Query_Results
<img width="1920" height="929" alt="Day19_Is_Stale__c_Query_Results" src="https://github.com/user-attachments/assets/f74ce1ee-7776-4e3e-b19b-ea1590ea8370" />
Shows the Query Editor results showing Applications with Is_Stale__c = true.

### Bonus Challenge — Cron Expression

`0 0 2 * * ?`

Runs every day at 2 AM.

Bonus — Every weekday at 7 AM:

`0 0 7 ? * MON-FRI`

### Key concepts
- Batch Apex
- Scheduled Apex
- Database.Batchable
- Database.QueryLocator
- Schedulable
- Cron expressions
- Custom Metadata-driven business rules

### Key takeaway
Batch Apex allows large volumes of records to be processed in manageable transactions, while Scheduled Apex automates recurring background processes without requiring manual execution.

---

## Day 20 — Talking to Other Systems

**Topic:** HTTP Callouts, JSON Parsing and Apex Testing

### Business Requirement

Recruiters need to identify a Candidate's City and State using their six-digit Indian PIN code instead of relying entirely on manually entered location details.

### What I implemented

- Added PIN Code, City and State fields to the Candidate object.
- Configured Remote Site Settings to allow Salesforce to communicate with the India Post API.
- Created the `PinCodeService` Apex class.
- Implemented HTTP GET callouts using `HttpRequest` and `HttpResponse`.
- Parsed the external API's JSON response using `JSON.deserializeUntyped()`.
- Retrieved District and State information from the API.
- Updated Candidate location details using the returned information.
- Created `PinCodeServiceTest` using `HttpCalloutMock`.
- Tested both successful API responses and unknown PIN code scenarios.

### API Endpoint

`https://api.postalpincode.in/pincode/500081`

### Example Result

| Field | Returned Value |
|---|---|
| PIN Code | 500081 |
| City / District | Hyderabad |
| State | Telangana |

### Testing

**Success scenario:**
- Mock HTTP response returns Hyderabad and Telangana.
- Apex assertions verify both returned values.

**Failure scenario:**
- Mock HTTP response returns `PostOffice: null`.
- `PinCodeException` is thrown for an unknown PIN code.

### Screenshots

#### Screenshot 1 — Candidate Fields  
<img width="1920" height="868" alt="Day20_CandidateLocationFields" src="https://github.com/user-attachments/assets/489463a0-faa3-489d-8b0a-85317339793b" />
Shows PIN Code, City and State field configurations.

#### Screenshot 2 — Remote Site Settings  
<img width="1920" height="698" alt="Day20_RemoteSiteSettings" src="https://github.com/user-attachments/assets/397e89af-be66-4b15-95d7-f85e4d3fd74a" />
Shows PostalPinCode with the India Post API URL and Active checked.

#### Screenshot 3 — PinCodeService Apex Class  
<img width="1920" height="1040" alt="Day20_PinCodeService" src="https://github.com/user-attachments/assets/36163ebb-4734-42c4-b3e5-3648fe0ffbfe" />
Shows Apex class showing HTTP request and JSON parsing. 

#### Screenshot 4 — Successful API Callout  
<img width="1920" height="869" alt="Day20_IndiaPostAPICallout" src="https://github.com/user-attachments/assets/040ef375-1f94-4b19-b323-6f1b5ecce0a0" />
Shows Execute Anonymous code and Debug Log showing City and State.

#### Screenshot 5 — Apex Test Results  
<img width="33%" alt="Day20_PinCodeServiceTest1" src="https://github.com/user-attachments/assets/84cfd7ad-360c-4f95-bf66-f0cc2d6a160b" />
<img width="33%" alt="Day20_PinCodeServiceTest2" src="https://github.com/user-attachments/assets/3d1f64b8-ea24-4f13-b871-a6154bbf2fa9" />
<img width="33%" alt="Day20_PinCodeServiceTest3" src="https://github.com/user-attachments/assets/239edb0f-07cf-4253-88b7-089ce74a29d4" />
Shows Both success and failure test methods passing. 

### Bonus Learning — Named Credentials

Named Credentials provide a secure and maintainable way to configure external endpoints and authentication separately from Apex code.
They are particularly useful when integrating with services that require API keys, OAuth tokens or other credentials.

### Key Concepts Learned
- HTTP Callouts
- HttpRequest and HttpResponse
- JSON.deserializeUntyped()
- Remote Site Settings
- HttpCalloutMock
- Test.setMock()
- Apex exception handling
- Named Credentials

### Key Takeaway
Salesforce can integrate with external systems through HTTP callouts. Using mock responses in Apex tests allows integration logic to be verified reliably without depending on external internet services.

---

## Day 21 — Break-Fix Lab: The Job That Never Ran

**Topic:** Apex Debugging, Null Handling and Batch Error Logging

### Incident
The nightly StaleApplicationBatch failed because the Default Recruiting Setting had an empty Stale_After_Days__c value.

Calling `.intValue()` on the null value caused a NullPointerException in the batch start() method.

### What I fixed
- Reproduced the failure by clearing Stale After Days.
- Inspected the failed execution in Setup → Apex Jobs.
- Updated `RecruitingSettings.current()` to handle missing configuration values.
- Added fallback values:
  - Max Active Applications: 3
  - Stale After Days: 14
- Created a new in-memory Custom Metadata configuration object instead of modifying a read-only metadata record.
- Updated `StaleApplicationBatch.finish()` to inspect AsyncApexJob.
- Added Error_Log__c records when batch execution errors occur.
- Successfully reran the batch.
- Restored the Nightly stale check schedule.

### Screenshots

#### Screenshot 1 — Failure Reproduction  
<img width="1920" height="587" alt="Day21_BatchFailure_Reproduction" src="https://github.com/user-attachments/assets/b8671d54-8a73-43bb-adcc-f00b682d7842" />
Apex Jobs showing the failed batch and null-related error.

#### Screenshot 2 — Configuration Fix  
<img width="1920" height="903" alt="Day21_RecruitingSettings_Fallback" src="https://github.com/user-attachments/assets/eb388714-f8a6-4d7f-9ca2-00f80272283a" />
RecruitingSettings.current() showing fallback values 3 and 14.

#### Screenshot 3 — Error Logging  
<img width="1920" height="1004" alt="Day21_Batch_Error_Logging" src="https://github.com/user-attachments/assets/ce4a4d83-01bd-42f5-b534-4fe67becf792" />
StaleApplicationBatch.finish() showing AsyncApexJob and Error_Log__c insertion.

#### Screenshot 4 — Successful Batch  
<img width="1920" height="624" alt="Day21_Batch_Success" src="https://github.com/user-attachments/assets/53dfb3db-f5bb-4b24-9b1f-06e7e9e87d95" />
Apex Jobs showing Completed and zero errors.

#### Screenshot 5 — Scheduled Job  
<img width="1920" height="794" alt="Day21_Nightly_Scheduled_Job" src="https://github.com/user-attachments/assets/d0fdca22-a28a-4e40-8ab2-cac2568fa065" />
Scheduled Jobs showing Nightly stale check.

### Bonus Challenge — TalentBridge Incident Note

**What failed:** The nightly StaleApplicationBatch failed because Stale_After_Days__c was left blank, causing a null-pointer exception in the start() method.  
**Why nobody noticed:** The batch failed before finish() executed, and there was no separate monitoring or notification for this start-phase failure.  
**Prevention:** Added safe fallback values (3 and 14) in RecruitingSettings.current() and implemented AsyncApexJob-based error logging in StaleApplicationBatch.finish() for batch execution failures.  

### Key Concepts Learned
- Null handling in Apex
- Safe navigation operator (`?.`)
- Null coalescing operator (`??`)
- Custom Metadata runtime behaviour
- AsyncApexJob
- Batch Apex error monitoring
- Error logging
- Scheduled Apex troubleshooting

### Key Takeaway
A reliable background process needs both defensive configuration handling and failure monitoring. A successful deployment is not enough; failures must be detectable and diagnosable.

---

