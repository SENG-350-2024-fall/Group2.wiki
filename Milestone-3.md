## 1. Construct Incrementally

This can be found at [Incremental Construction](https://github.com/SENG-350-2024-fall/Group2/wiki/Incremental-Construction).

## 2. Architecture Tactics for Availability

This can be found at [Architecture Tactics ‐ Availability](https://github.com/SENG-350-2024-fall/Group2/wiki/Architecture-Tactics-%E2%80%90-Availability).

## 3. Design Patterns

This can be found at [Design Patterns](https://github.com/SENG-350-2024-fall/Group2/wiki/Design-Patterns).

## 4. Updated Diagrams and System Description

### Sequence Diagrams
For this milestone we have decided to rework our sequence diagrams in order to better fit our changed requirements and actual implementation of the application. For the most part, there were minimal changes made, but we have added exceptions for the necessary handling that was done either to meet the availability architectural tactic and changed certain workflows where needed.
#### Doctor - View Patient Information
The doctor sequence diagram relates to viewing the patient information of the next patient in the queue. This is a workflow that was implemented in this milestone, and while implementing it, we found that there were a number of alternate work flows created. In particular, whenever reading or writing to a database, and populating the UI components there was a need for added exception detection and handling. This was done in part with the design patterns and availability tactics, but needed to be reworked in this diagram as well. We have added alternate flows for the three exception detections that were added in our code for authentication failure, query failure, and saving data failure.

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/sequence_diagrams/Updated%20Sequence%20Diagram%20-%20Doctor.png)

### Class Diagram
For this milestone, we decided to add some functionality to our app administrator, change some of the fields for the patient questionnaire and adjust some of the healthcare workers' functions. These changes were made in the class diagram and some of which have been implemented in this milestone (The rest will be implemented in our 3rd sprint, Milestone 4).
![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/virtualER_ClassDiagram.png)

## 5. Contributions

### Sam
- Implemented the strategy pattern for the healthcare professional page
- Updated the doctor sequence diagram to handle exception checks
- Availability Tactic - Exception Detection when reading from the database
- Added ability to add users from the healthcare professional page
- Added functionality for the view current patient button

### Matt
- Implemented the adapter pattern for the data flow between the client forms and database
- Updated the Class diagram to include changes and updates to the users
- Wrote the Wiki Description and Implementation for the Ping Avalibility Tactic
- Wrote the Wiki Description and Implementation for the Adapter Design Pattern
- Added the database and API to our application, letting users store and retrieve data
- Added the ability for the admin to add new users and ERs to the system

### Menoa
- Implemented the universal questionaire component in ui/components
- Integrated the questionaire into the patientpage
- Implemented a heartbeat within the header component that pings the website, ensuring its active
- Removed hard coded portions of the patientpage
- Implemeted an iterator method in the patientpage that displays the ER's

### Brandon
- Implemented the ping database feature.
- Implemented the database heartbeat feature.
- Created file to simultaneously test and simulate the ping and heartbeat.
- Implemented the singleton design pattern in code and on the wiki.
- Created the wiki page for the exception prevention architectural tactic.

### Rafael
- Implemented authentication and role-based access control
- Wrote the Wiki Description and Implementation for the Redundant Backup Availability Tactic
- Wrote the Wiki Description and Implementation for the Observer Design Pattern
- Converted Page API routes to App API routes
- Extracted client components from pages to make them Server Components that can have asynchronous logic