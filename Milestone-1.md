## 1. System Description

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

### v. ER Receptionist

### vi. Shared Use Cases