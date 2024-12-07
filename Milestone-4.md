## 1. Architecture Package
See [SAD Page](https://github.com/SENG-350-2024-fall/Group2/wiki/SAD)
## 2. Architecture Package Review
See [SAD Review Page](https://github.com/SENG-350-2024-fall/Group2/wiki/SAD-Review)
## 3. Updated Design Diagrams and System Description

### Design Diagrams

No design diagrams needed to be updated.

### System Description

#### **Medical Information System To Enhance Resources for Emergency Departments - Virtual ER**

**Problem:** Patients are often left wondering whether they need to visit the Emergency Room (ER) based on their condition, which leads to them becoming crowded and overloaded. The "Virtual ER" system will be designed to help with this situation.

**Main Idea:** People who feel that they need to visit an ER will be able to use Virtual ER to understand the current load of ERs in their area and determine whether they need to visit the ER or follow some other course of action. Their questionnaire results will decide whether they need to come to the ER. If they need to come to the ER, they will enter the treatment queue; otherwise, the system will direct the patient with their next steps.

**Details:** They will be able to register or sign in to an account online and undergo a questionnaire to determine whether they really should visit the ER or potentially follow another course of action, like going to a regular primary care clinic, taking over-the-counter medication, or contacting the nurse/clinician hotline over the phone or Internet.

Patients with conditions deemed "critical" will be immediately notified to seek emergency attention via calling 911.

Patients who have taken the questionnaire and still need to visit the ER are added to the treatment queue through the system and will be notified to come to the ER when they are close to the front of the queue.

Patients who have taken the questionnaire and do not need to visit the ER will be provided with recommendations such as going to a regular primary care clinic, taking over-the-counter medication, or contacting the nurse/clinician hotline over the phone or Internet.

Patients who cannot take the online questionnaire will be directed to visit an ER in person. 

Individual ERs will be connected to the web service and update the wait times in real time.

Doctors should be able to view the queue of patients for their ER and the information relating to that patient obtained throughout the triaging process. 

Doctors should be able to view the criticality of the current patient based on their triaging and questionnaire results, with priority going to patients in more critical states.

## 4. Finish the implementation of your system
See [Incremental Construction](https://github.com/SENG-350-2024-fall/Group2/wiki/Incremental-Construction#milestone-4-goals)
## 5. Contribution Summary
### Rafael
- Implemented the ER Requests and ER Request Queue features
- Implemented patient account registration
- Co-created SAD review plan
- Summarized and analyzed review results
- Updated system description
### Sam
- Implemented the ability to change the status of admitted patients in the queue
- Implemented sorting in patient queue and ER Requests
- Added calculations for ER wait times based on patients and SOI in patient queue and database triggers
- Co-created SAD review plan and performed reviews
- Recorded brief video documenting work completed
### Brandon
- Created view mapping section for the SAD
- Created glossary and acronyms section for SAD
- Reviewed old diagrams
### Matt
- Implemented the User display table and feature to add new users to the admin page
- Implemented the ER display table on the admin page
- Brainstormed and co-wrote the SAD review document
### Menoa
- Wrote Documentation Roadmap and Overview on SAD
- Wrote Architecture Background on SAD
- Wrote Module Views on SAD
- Wrote C&C Views on SAD
- Wrote Allocation Views on SAD