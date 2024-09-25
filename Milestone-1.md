## 1. System Description

#### **Medical Information System To Enhance Resources for Emergency Departments - Virtual ER**

**Problem:** Patients are often left wondering whether they need to visit the Emergency Room (ER) based on their condition, which leads to them becoming crowded and overloaded. The "Virtual ER" system will be designed to help with this situation.

**Main Idea:** People who feel that they need to visit an ER will be able to use Virtual ER to understand the current load of ERs in their area and determine whether they need to visit the ER or follow some other course of action. Their questionnaire results will decide whether they need to come to the ER. If they need to come to the ER, they will enter the treatment queue; otherwise, the system will direct the patient with their next steps.

**Details:** They will be able to sign up for or login to an account online and undergo a questionnaire to determine whether they really should visit the ER or potentially follow another course of action, like going to a regular primary care clinic, taking over-the-counter medication, or contacting the nurse/clinician hotline over the phone or Internet.

Patients whose conditions are deemed "critical" will be immediately notified to seek emergency attention via calling 911.

Patients who have taken the questionnaire and still need to visit the ER are added to the treatment queue through the system and will be notified to come to the ER when they are close to the front of the queue.

Patients who have taken the questionnaire and do not need to visit the ER will be provided with recommendations such as going to a regular primary care clinic, taking over-the-counter medication, or contacting the nurse/clinician hotline over the phone or Internet.

Patients who are unable to take the online questionnaire will be directed to come to an ER in person. 

Individual ERs will need to be connected to the web service and update the wait times in real-time.

Doctors should be able to view the queue of patients with scheduled appointments for their ER, as well as view the information relating to that patient obtained throughout the triaging process. 

Doctors should be able to view the criticality of the current patient based on their triaging and questionnaire results, with priority going to patients in a critical state.

## 2. Use Case View

### i. Patient

#### Use Case Diagram
![Patient Use Case Diagram](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_1/use_case_diagrams/patient/plantuml.png)

#### Use Case Textual Descriptions

| Use Case                  | UC-Patient-1 View ER Conditions |
| ------------------------- | - |
| Description               | View the current wait times of ERs in the patient's area |
| Actors                    | Patient |
| Assumptions               | Patient is logged in |
| Steps                     | 1\. Patient tells system that they want to view ER conditions.<br>2\. System displays ERs in the area and their wait times |
| Variations (optional)     | |
| Non-Functional (optional) | |
| Issues                    |

| Use Case                  | UC-Patient-2 Do Virtual Triage |
| ------------------------- | - |
| Description               | Patient does an online questionnaire to determine if they should come to the ER |
| Actors                    | Patient |
| Assumptions               | Patient is logged in |
| Steps                     | 1\. Patient tells system that they want to get triaged.<br>2\. System displays questions.<br>3\. patient answers questions. |
| Variations (optional)     | |
| Non-Functional (optional) | |
| Issues                    | What are the questions? |

| Use Case Extension        | UC-Patient-2-1 Enter Patient Queue extends UC-Patient-2 |
| ------------------------- | - |
| Change                    | Happens when the system determines that the patient should enter the ER queue |
| Steps                     | 4\. System tells patient that they should come to the ER<br>5\. Patient selects ER to go to<br>6\. System adds patient to patient queue |
| Variations (optional)     | |
| Non-Functional (optional) | |
| Issues                    |

| Use Case Extension        | UC-Patient-2-2 Get Recommendations extends UC-Patient-2 |
| ------------------------- | - |
| Change                    | Happens when the system determines that the patient does not need to enter the ER queue |
| Steps                     | 4\. System displays alternative recommandations to patient. |
| Variations (optional)     | **#4.1** **If** the system determines that the patient's condition is critical<br>**then** the system will tell the patient to call 911 or drive to the nearest ER |
| Non-Functional (optional) | |
| Issues                    | What are the alternatives? |

| Use Case                  | UC-Patient-3 Register |
| ------------------------- | - |
| Description               | Create a new patient account |
| Actors                    | Patient |
| Assumptions               | Patient does not already have an account |
| Steps                     | 1\. Patient tells system that they want to create an account.<br>2\. System displays fields for the patient to fill.<br>3\. Patient fills fields. |
| Variations (optional)     | |
| Non-Functional (optional) | |
| Issues                    | What are the fields? |

### ii. Doctor

### iii. Nurse

### iv. App Administrator

#### Use Case Diagram
![Patient Use Case Diagram](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_1/use_case_diagrams/App%20Admin/App%20Administrator%20Use%20Cases.png)

#### Use Case Textual Descriptions

| Use Case                  | UC-AppAdmin-1 Add ER                                                                                                                                        |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | Inputs details for new ER that gets added to the ER Map                                                                                                     |
| Actors                    | App Admin                                                                                                                                                   |
| Assumptions               | App Admin is logged in and has the nessesary details to add new ER                                                                                          |
| Steps                     | 1\. Admin selects "add new ER" button<br>2\. Admin adds name, location, capacity and staff to new location<br>3\. Admin selects confirm and new ER is added |
| Variations (optional)     |                                                                                                                                                             |
| Non-Functional (optional) |                                                                                                                                                             |
| Issues                    | Admin could add a new ER without the permission of the facility                                                                                             

| Use Case                  | UC-AppAdmin-2 View ER                                                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description               | Information displayed about the ER and buttons to edit or remove ER                                                                                          |
| Actors                    | App Admin                                                                                                                                                    |
| Assumptions               | App Admin is logged in                                                                                                                                       |
| Steps                     | 1\. Admin searches for ER<br>2\. Admin selects "View ER"<br>3\. The page now displays information about the ER and buttons to<br>edit or remove the location |
| Variations (optional)     |                                                                                                                                                              |
| Non-Functional (optional) |                                                                                                                                                              |
| Issues                    |

| Use Case Extension        | UC-AppAdmin-2-1 Edit ER extends UC-AppAdmin-2                                                                                                                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Change                    | Happens when the Admin clicks "Edit ER" within the View ER display                                                                                                                                                   |
| Steps                     | 4\. System turns the information in the view ER window from read to edit<br>5\. The edit button turns into a save button<br>6\. Admin can edit any information that is needed to be changed<br>7\. Admin clicks save |
| Variations (optional)     |                                                                                                                                                                                                                      |
| Non-Functional (optional) |                                                                                                                                                                                                                      |
| Issues                    |

| Use Case Extension        | UC-AppAdmin-2-2 Remove ER extends UC-AppAdmin-2                                                                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Change                    | Happens when the Admin clicks "Remove ER" within the View ER display                                                                                                                                   |
| Steps                     | 4\. System has a popup which asks you to type "confirm"<br>5\. Admin types "confirm" and clicks "remove"<br>6\. Admin is sent back to main page with a notification that<br>says the ER is now removed |
| Variations (optional)     |                                                                                                                                                                                                        |
| Non-Functional (optional) |                                                                                                                                                                                                        |
| Issues                    |

| Use Case                  | UC-AppAdmin-3 Add User                                                                                                                                                                                                                    |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | Inputs details and role of new User that gets added to the system                                                                                                                                                                         |
| Actors                    | App Admin                                                                                                                                                                                                                                 |
| Assumptions               | App Admin is logged in and has the nessesary details to add new user                                                                                                                                                                      |
| Steps                     | 1\. Admin selects "add new User" button<br>2\. Admin adds name, personal info, contact and role to the new user<br>3\. Admin selects confirm and new User is added<br>4\. The user is contacted regarding their new account in the system |
| Variations (optional)     |                                                                                                                                                                                                                                           |
| Non-Functional (optional) |                                                                                                                                                                                                                                           |
| Issues                    | Admin could add a new User without the permission from the person                                                                                                                                                                         

| Use Case                  | UC-AppAdmin-4 View User                                                                                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | Information displayed about the User and buttons to edit or remove them                                                                                    |
| Actors                    | App Admin                                                                                                                                                  |
| Assumptions               | App Admin is logged in                                                                                                                                     |
| Steps                     | 1\. Admin searches for user<br>2\. Admin selects "View user"<br>3\. The page now displays information about the user and buttons to<br>edit or remove them |
| Variations (optional)     |                                                                                                                                                            |
| Non-Functional (optional) |                                                                                                                                                            |
| Issues                    |

| Use Case Extension        | UC-AppAdmin-4-1 Edit ER extends UC-AppAdmin-4                                                                                                                                                                          |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Change                    | Happens when the Admin clicks "Edit User" within the View User display                                                                                                                                                 |
| Steps                     | 4\. System turns the information in the view User window from read to edit<br>5\. The edit button turns into a save button<br>6\. Admin can edit any information that is needed to be changed<br>7\. Admin clicks save |
| Variations (optional)     |                                                                                                                                                                                                                        |
| Non-Functional (optional) |                                                                                                                                                                                                                        |
| Issues                    |

| Use Case Extension        | UC-AppAdmin-4-2 Remove ER extends UC-AppAdmin-4                                                                                                                                                          |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Change                    | Happens when the Admin clicks "Remove User" within the View User display                                                                                                                                 |
| Steps                     | 4\. System has a popup which asks you to type "confirm"<br>5\. Admin types "confirm" and clicks "remove"<br>6\. Admin is sent back to main page with a notification that<br>says the User is now removed |
| Variations (optional)     |                                                                                                                                                                                                          |
| Non-Functional (optional) |                                                                                                                                                                                                          |
| Issues                    |

| Use Case                  | UC-AppAdmin-5 Run Metrics                                                                                                                                                                                                                                                   |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | Admin can run metrics on the system or a selection of the system to see visualized data on users, triages and ER's                                                                                                                                                          |
| Actors                    | App Admin                                                                                                                                                                                                                                                                   |
| Assumptions               | App Admin is logged in                                                                                                                                                                                                                                                      |
| Steps                     | 1\. Admin selects an ER, a User or "Full Analysis"<br>2\. Admin clicks "Run Metrics"<br>3\. The system gathers the needed data and produces a layout of<br>data visualizations (Charts, tables, graphs, etc.)<br>4\. Admin has the option to email, export or print report. |
| Variations (optional)     |                                                                                                                                                                                                                                                                             |
| Non-Functional (optional) |                                                                                                                                                                                                                                                                             |
| Issues                    |

### v. ER Receptionist

### vi. Shared Use Cases