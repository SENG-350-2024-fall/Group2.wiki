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
| Description               | View the current wait times of ERs in the patient's aea |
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

#### Use Case Diagram
![Patient Use Case Diagram](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_1/use_case_diagrams/Doctor/Doctor%20use%20case%20diagram.png)

#### Use Case Textual Descriptions

| Use Case                  | UC-Doctor-1 Log in|
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | A user can access the system using valid login credentials and each user can see only information relevant to their user type|
| Actors                    | Doctor, Patient, Nurse, IT Administrator, ER Receptionist|
| Assumptions               | The system is online and reachable|
| Steps                     | 1\. User navigates to the application login screen<br>2\. User enters their username and password<br>3\. User presses the login button<br>4\. System receives login request and validates credentials<br>5\. System verifies login credentials<br>6\. The user is granted access to their appropriate features<br>and functionality of the system according to their role |
| Variations (optional)     | #5 System authenticates the user or<br>System returns invalid credential message|
| Non-Functional (optional) ||
| Issues                    | How is the user data stored securely? How is active session information stored by the system and in the application?|

| Use Case                  | UC-Doctor-2 Log out|
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Description               | Sign out of the system|
| Actors                    | Doctor, Patient, Nurse, IT Administrator, ER Receptionist|
| Assumptions               | The user is logged in and the system currently maintains an active session for that user|
| Steps                     | 1\. User clicks the logout button<br>2\. System terminates the session of the user<br>3\. User is redirected to the login screen |
| Variations (optional)     | #2 No active session is found or<br>The active session is found and terminated|
| Non-Functional (optional) ||
| Issues                    | How is the session data stored by the system and on the local instances? How is it securely cleared in both locations?|

| Use Case                  | UC-Doctor-3 View Patient Information|
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description| Doctor is able to view all patient information relevant to the appointment|
| Actors| Doctor|
| Assumptions| The doctor is signed in to the system|
| Steps| 1\. Doctor navigates to current patient from the dashboard<br>2\. Doctor selects "View Patient Information"<br>3\. Application retrieves the patient information and presents<br>it to the user |
| Variations (optional)     ||
| Non-Functional (optional) ||
| Issues| What if the system is down? Should the patient information be stored locally, and if so, how?|

| Use Case| UC-Doctor-4 View Patient Queue|
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description| A doctor is able to view the list of upcoming patients and room numbers associated with them|
| Actors| Doctor|
| Assumptions| The doctor is logged in to the system and the system and computer are always online|
| Steps| 1\. Doctor navigates to the main dashboard<br>2\. Doctor requests to view the current queue from the dashboard<br>3\. System returns queue of patients |
| Variations (optional)     | #3 System returns up to date queue or<br>System can't be reached and most recently fetched<br>queue is retrieved|
| Non-Functional (optional) ||
| Issues| What does the system do if there is no backup of the queue and either the computer in use has no internet or the system is offline?|

| Use Case                  | UC-Doctor-5 View Current Patient|
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | A doctor views the current patient in the system to view the current condition, room number, and other relevant patient information that can be digested at a glance|
| Actors                    | Doctor|
| Assumptions               | Doctor is logged in to the system and the patient queue has at least one patient in it|
| Steps                     | 1\. Doctor navigates to the patient queue<br>2\. Doctor selects "View Current Patient"<br>3\. The application returns the patient at the top of the<br>queue's room number, condition, and other necessary<br>information |
| Variations (optional)     | #3 System retrieves the first patient in the queue or<br>System can't be reached and the top of the queue is<br>retrieved locally and the doctor is notified of this|
| Non-Functional (optional) ||
| Issues                    | What if new patients are added and should be next in queue, but the system cannot be reached?|

| Use Case Extension | View Medical History Extends UC-Doctor-3 View Patient Information|
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description        | From the patient information page, doctors should have the ability to access potentially relevant medical history|
| Steps              | 1\. Doctor navigates to a patient's information page<br>2\. Doctor requests patient medical history from the system<br>3\. System returns relevant patient medical history |
| Issues             | Should this be stored locally on the app? If so, how can this be done securely? How can the transmission of that data be secure?|

| Use Case Extension | View Questionnaire Results Extends UC-Doctor-3 View Patient Information|
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description        | From the patient information page, doctors should have the ability to view the questionnaire results specifically if the patient filled it out|
| Steps              | 1\. Doctor navigates to a patient's information page<br>2\. Doctor requests the questionnaire results from the system<br>3\. The system returns questionnaire results |
| Issues             | What if the patient did not fill out the questionnaire|

### iii. Nurse

#### Use Case Diagram
![Nurse Use Case Diagram](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_1/use_case_diagrams/nurse/Nurse%20Usecase%20Diagram.PNG)

| Use Case                  | UC-Nurse-1 Keep Track of ER Queue                                                                                                                          |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | View the queue of patients waiting on treatment for the ER                                                                                                 |
| Actors                    | Nurse                                                                                                                                                      |
| Assumptions               | Nurse is logged in                                                                                                                                         |
| Steps                     | 1\. Nurse accesses patient queue<br>2\. Nurse checks patient wait times and triage status<br>3\. Nurse can adjust order of patients based on provided info |
| Variations (optional)     |                                                                                                                                                            |
| Non-Functional (optional) |                                                                                                                                                            |
| Issues                    |                                                                                                                                                            |

| Use Case                  | UC-Nurse-2 Update ER Wait Time                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------- |
| Description               | Nurse updates wait time for the ER in real time                                                         |
| Actors                    | Nurse updates wait time for the ER in real time                                                         |
| Assumptions               | Nurse is logged in and can adjust wait times                                                            |
| Steps                     | 1\. Nurse updates wait time based on the number of patients<br>2\. System informs patients of wait time |
| Variations (optional)     |                                                                                                         |
| Non-Functional (optional) |                                                                                                         |
| Issues                    |                                                                                                         |

| Use Case                  | UC-Nurse-3 Nurse Communicates With Patient                                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | Nurse talks to patients who are recommended to contact the nurse for advice                                                                                                  |
| Actors                    | Nurse, Patient                                                                                                                                                               |
| Assumptions               | The patient has answered the questionnaire and needs further help                                                                                                            |
| Steps                     | 1\. Nurse views patient's records and questionnaire results<br>2\. Nurse communicates with patient through available means<br>3.Nurse provides further advice to the patient |
| Variations (optional)     |                                                                                                                                                                              |
| Non-Functional (optional) |                                                                                                                                                                              |
| Issues                    |                                                                                                                                                                              |

| Use Case                  | UC-Nurse-4 Nurse Reviews Patient Information                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | The nurse reviews the patients information in the system                                                                                       |
| Actors                    | Nurse, Doctor                                                                                                                                  |
| Assumptions               | The patient has completed the questionnaire and has been added to the queue                                                                    |
| Steps                     | 1, Nurse gets patient triage data and results<br>2\. Nurse observes triage results<br>3\. Nurse gives information to the doctor for suggestion |
| Variations (optional)     |                                                                                                                                                |
| Non-Functional (optional) |                                                                                                                                                |
| Issues                    |                                                                                                                                                |

| Use Case                  | UC-Nurse-5 Nurse Manages Triage Order                                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description               | The nurse prioritizes critical patients in the queue                                                                                                         |
| Actors                    | Nurse, Doctor                                                                                                                                                |
| Assumptions               | The nurse is viewing a critical patients questionnaire                                                                                                       |
| Steps                     | 1\. Nurse observes a critical patients questionnaire<br>2\. Nurse confirms the patients critical status<br>3\. Nurse alerts emergency services and doctor(s) |
| Variations (optional)     |                                                                                                                                                              |
| Non-Functional (optional) |                                                                                                                                                              |
| Issues                    |                                                                                                                                                              |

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

### v. ER Staff

#### Use Case Diagram
![Patient Use Case Diagram](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_1/use_case_diagrams/ER%20Staff/ERStaff%20Use%20Case%20Diagram.png)

| Use Case                  | UC-ERStaff-1 Update ER Wait Times                                                                                                                                                                                                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | ER staff can update ER wait times                                                                                                                                                                                                                                                                                      |
| Actors                    | ER Staff                                                                                                                                                                                                                                                                                                               |
| Assumptions               | App has been logged into by the ER Staff and they are working in their homepage.                                                                                                                                                                                                                                      |
| Steps                     | 1\. ER Staff selects the "Update wait times"<br>2\. ER Staff is presented with all ER's and there current wait times<br>3\. ER Staff selects the ER room time they wish to change<br>4\. ER Staff changes the time accordingly and presses enter to confirm<br>5\. System sends notification to all patients |
| Variations (optional)     |                                                                                                                                                                                                                                                                                                                        |
| Non-functional (optional) |                                                                                                                                                                                                                                                                                                                        |
| Issues                    |

| Use Case                  | UC-ERStaff-2 Confirm ER Appointment                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Description               | ER Staff can confirm requested appointments                                                                   |
| Actors                    | ER Staff                                                                                                      |
| Assumptions               | App has been logged into by ER Staff and they are working within their homepage                               |
| Steps                     | 1\. ER Staff selects new patients<br>2\. ER Staff selcts confirm patient<br>3\. Patient is notified by system |
| Variations (optional)     |                                                                                                               |
| Non-functional (optional) |                                                                                                               |
| Issues                    | Multiple requested appointments from one patient                                                              |

| Use Case                  | UC-ERStaff-3 Manage Patient Triage                                                                                                                                                                            |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | ER Staff is able to manage all the patients in the triage                                                                                                                                                     |
| Actors                    | ER Staff                                                                                                                                                                                                      |
| Assumptions               | App is logged in by ER Staff and they have selected the triage option form the homepage                                                                                                                       |
| Steps                     | 1\. ER Staff selects "manage patient"<br>2\. ER Staff chooses follow-up instructions<br>3\. ER Staff adds unique instructions<br>4\. ER Staff clicks "send instructions"<br>5\. System send user instructions |
| Variations (optional)     |                                                                                                                                                                                                               |
| Non-functional (optional) |                                                                                                                                                                                                               |
| Issues                    |

| Use Case                  | UC-ERStaff-4 Appointment Rescheduling                                                                                                                          |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | ER Staff is able to reschedule in person patients.                                                                                                                  |
| Actors                    | ER Staff                                                                                                                                                              |
| Assumptions               | App is logged in by ER Staff and they are within the manage appointments section                                                                                      |
| Steps                     | 1\. ER Staff selects reschedule on the right side of a patient's appointment<br>2\. ER Staff enters rescheduling options<br>3\. System send user rescheduling options |
| Variations (optional)     |                                                                                                                                                                       |
| Non-functional (optional) |                                                                                                                                                                       |
| Issues                    |

| Use Case                  | UC-ERStaff-5 Send Critical Care Notification                                                                                        |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Description               | ER Staff can send a critical care notification during an emergency                                                                  |
| Actors                    | ER Staff                                                                                                                            |
| Assumptions               | App is logged in by ER Staff and the are within their main menu                                                                     |
| Steps                     | 1\. ER Staff selects the "critical care" icon<br>2\. ER Staff selects "send notification"<br>3\. System alerts Doctor of urgent need |
| Variations (optional)     |                                                                                                                                     |
| Non-functional (optional) |                                                                                                                                     |
| Issues                    |

| Use Case Extension        | UC-ERStaff-3-1 Add Patient extends UC-ERStaff-3                             |
| ------------------------- | --------------------------------------------------------------------------- |
| Description               | ER Staff can add in-person patient to the triage                            |
| Actors                    | ER Staff                                                                    |
| Assumptions               | App is logged in by ER Staff and they are within the patient triage         |
| Steps                     | 1\. ER Staff selects 'add patient"<br>2\. System adds patient to the triage |
| Variations (optional)     |                                                                             |
| Non-functional (optional) |                                                                             |
| Issues                    |

| Use Case Extension        | UC-ERStaff-3-1 Remove Patient extends UC-ERStaff-3                                   |
| ------------------------- | ------------------------------------------------------------------------------------ |
| Description               | ER Staff can remove in person patients into triage                                   |
| Actors                    | ER Staff                                                                             |
| Assumptions               | App is logged in by ER Staff and they are within the patient triage                  |
| Steps                     | 1\. ER Staff selects "remove patient"<br>2\. System removes patients from the triage |
| Variations (optional)     |                                                                                      |
| Non-functional (optional) |                                                                                      |
| Issues                    |

### vi. Shared Use Cases

| Use Case                  | Log in|
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description               | A user can access the system using valid login credentials and each user can see only information relevant to their user type|
| Actors                    | Doctor, Patient, Nurse, IT Administrator, ER Receptionist|
| Assumptions               | The system is online and reachable|
| Steps                     | 1\. User navigates to the application login screen<br>2\. User enters their username and password<br>3\. User presses the login button<br>4\. System receives login request and validates credentials<br>5\. System verifies login credentials<br>6\. The user is granted access to their appropriate features<br>and functionality of the system according to their role |
| Variations (optional)     | #5 System authenticates the user or<br>System returns invalid credential message|
| Non-Functional (optional) ||
| Issues                    | How is the user data stored securely? How is active session information stored by the system and in the application?|

| Use Case                  | Log out|
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Description               | Sign out of the system|
| Actors                    | Doctor, Patient, Nurse, IT Administrator, ER Receptionist|
| Assumptions               | The user is logged in and the system currently maintains an active session for that user|
| Steps                     | 1\. User clicks the logout button<br>2\. System terminates the session of the user<br>3\. User is redirected to the login screen |
| Variations (optional)     | #2 No active session is found or<br>The active session is found and terminated|
| Non-Functional (optional) ||
| Issues                    | How is the session data stored by the system and on the local instances? How is it securely cleared in both locations?|