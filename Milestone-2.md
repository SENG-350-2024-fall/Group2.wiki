## 1. Construct incrementally

Included as a separate page, "Incremental Construction"

## 2. Class Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/virtualER_ClassDiagram.png)

**Textual Description:** This Class Diagram outlines the class structure for our system. It outlines how various user types inherit from the base user class, how our ER and ER_Request Queue relate, and how the questionnaire survey gets tracked. During implementation, these classes will mostly all map to entities in the database where the attributes will be stored, and the class methods will be implemented through various buttons and features the corresponding user uses. 

## 3. Collaboration Models

**Note:** When each actor logs into the Virtual ER System, they are taken to their respective dashboards.

### i. Doctor Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationDoctor.png)

### ii. Nurse Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationNurse.png)

### iii. Patient Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationPatient.png)

### iv. App Administrator Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationITAdministrator.png)

### v. ER Receptionist Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationERReceptionist.png)

**Textual Description:** These collaboration diagrams show how the different actors interact with their relevant components of the Virtual ER System.

## 4. Sequence Models

### i. App Admin - Add ER Sequence

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/admin_sequence.png)

**Textual Description:** This diagram shows the sequence the App Admin follows when adding a new ER to the system. They start with opening the "add ER" popup where they add all the necessary data to the form. Then they click save and the data gets added as a new ER entity to the database. If this fails, an error notification is sent to the Add ER popup, and if it succeeds, the popup is closed and the user is sent back to their admin dashboard.

### ii. Nurse - Sequence

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/sequence_diagrams/sequenceNurse.png)

**Textual Description:** This diagram shows how the nurse actor interacts with the system. The nurse accesses their dashboard where they can view patient information, assess the patients condition, determine communication method for patient (not critical, emergency, or escalate).

### iii. Doctor - View patient information sequence

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/sequence_diagrams/Doctor%20Sequence%20Diagram%20-%20View%20Current%20Patient.png)

**Textual Description:** This sequence diagram represents the workflow for a doctor interacting with the healthcare professional dashboard. It demonstrates the general use cases and set of steps necessary from logging in to viewing patient data and the patient queue. It also shows how the healthcare dashboard will interact with other aspects of our system such as the local cache of data stored within the application, and the ER Data database for a respective doctor’s emergency room.  The process starts with authentication with the login server, followed by a query to populate the patient queue. From here, the doctor may choose to view the current patient’s information. This is the general workflow for a doctor using the system and is used to visualize system interactions and streamline implementation of data retrieval and display for doctors.

### iv. ER Staff - Sequence

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MenoaDiagrams/ERStaff_SequenceImage.png)

**Textual Description:** The sequence diagram outlines the interactions between the ER Staff and the Patient Triage System. The ER Staff begins by entering their credentials into the Login System, which validates them via the Patient Database. After logging in, the ER Staff accesses the Main Page to view patient triage data. When modifying a patient's details, the Triage View retrieves the information from the database and allows updates. Depending on the outcome, the system either displays an error message for a failed update or confirms success. Finally, when removing a patient from triage, the system attempts to delete the record and provides feedback based on whether the deletion was successful, concluding with the ER Staff logging out.

### v. Patient - Do Virtual Triage Sequence

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/sequence_diagrams/patient/plantuml.png)

**Textual Description:** This sequence diagram represents the messages passed between classes when a patient logs in and completes the virtual triage. It also shows the alt flow that depends on the result of the questionnaire.

## 5. Activity Diagram

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/SamDiagrams/Activity%20Diagram.png)


**Textual Description:** The activity diagram represents the interactions between various actors, in this case doctors, patients, nurses, ER staff, and application administrators in collaboration with the Virtual ER system. In particular, I have shown how they interact with the database, since the UI is modeled in many of our other diagrams such as the sequence diagrams. It maps out workflows like patients taking a virtual triage, doctors accessing the patient queue and data, nurses updating ER wait times, administrators managing the system, and ER staff confirming appointments. The diagram is used to represent responsibilities of each actor and how those processes affect the system, in this case the database, and other actors involved in those responsibilities. App administrators skip the login step in this case as they act more like a super user than someone that would go through the normal webpage interactions. 

## 6. State Models

### i. App Admin

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/admin_state.png)

**Textual Description:** This diagram describes the admin dashboard state and the various state changes that may occur from it. These include opening a particular user or ER view, as well as adding a new ER or User. The states displayed include a confirmation window that opens for removing ERs or users to ensure accidents that could put users at risk don't occur.

### ii. Nurse

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/state_diagrams/stateNurse.png)

**Textual Description:** This diagram shows the process for the nurse navigating through the Virtual ER system; The nurse starts as idle, logs in, views patient queue, and handles the patient. 

### iii. Doctor Dashboard State Diagram

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/state_diagrams/DoctorPageStates.png)

**Textual Description:** This state diagram represents the various states and transitions within a doctor’s dashboard interface, known within our program as the healthcare professional dashboard since it is combined with the ER Staff and Nurse roles as well. It highlights user actions such as removing patients from the patient queue, viewing patient information, and logging out. These actions are represented by arrows that lead to different program states based on the actions that the users perform. Since the healthcare professional page is used mainly to view the patient queue and view patient information, there are not too many states. Every unique process begins from the doctor’s dashboard and then follows a series of choices that can be followed out by the user which lead to different states of the program. Every action from the main dashboard leads to various popups for the user based on their actions.

### iv. ER Staff

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MenoaDiagrams/ERStaff_StateImage.png)

**Textual Description:** The state diagram outlines the workflow for ER Staff after logging into the system, starting with the transition to the Main Page. From there, the staff can access the Triage View to see the list of patients waiting for treatment. In this view, they can select a patient to modify, leading to the Modify Patient Form, where they can either update the patient’s details and return to the Triage View or cancel the modification. Additionally, the staff can choose to remove a patient, which prompts a transition to the Remove Patient Confirmation state, allowing them to confirm or cancel the removal, ultimately returning to the Triage View. Lastly, the ER Staff can log out, returning to the Main Page. This diagram effectively illustrates the various states and transitions involved in managing patient information within the ER system.

### v. Patient

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/state_diagrams/patient/plantuml.png)

**Textual Description:** This diagram represents the interfaces the patient can see as states. It shows the actions a patient can take on any screen and what they will see after. \
It starts from the login screen and it includes the login, register, logout, and triage flows. It also describes the behaviour of the system depending on the outcome of the triage questionnaire.

## 7. Data Flow Models

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MenoaDiagrams/DFD_level0.png)

**Textual Description:** The diagram illustrates the interaction between four web pages—Login Page, Medical Professional Page, Admin Page, and Patient Page—and an external database. The Login Page validates user credentials, receiving a response, while the Medical Professional Page requests and retrieves patient records. The Admin Page manages user accounts, receiving confirmation of actions, and the Patient Page queries the database for appointment details. Overall, the external database acts as a central hub, processing requests and returning information to facilitate user interactions within the system.

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MenoaDiagrams/DFD_level1.png)

**Textual Description:** The Level 1 Data Flow Diagram (DFD) outlines the interactions among Patients, Medical Professionals, and Admins with key system components: the Login Process, Medical Professional Page, Admin Page, and Patient Page. In the Login Process, Patients enter their credentials (Action 1.1), which are verified against the Database (Action 1.2). Upon successful authentication, users are redirected to their respective pages based on their roles (Actions 1.4, 1.5, 1.6). The Medical Professional Page enables Medical Professionals to manage the patient queue by adding or removing patients (Actions 2.4, 2.5) and updating requests (Action 2.6), with notifications sent to Patients about changes (Action 2.7). On the Admin Page, Admins update wait times (Action 3.2) and modify core functionalities (Action 3.4), receiving status updates from the Triage System (Action 3.5). The Patient Page allows Patients to view nearby emergency rooms and wait times (Action 4.1), create or remove appointments (Actions 4.2, 4.3), and receive real-time updates (Action 4.7). This DFD effectively illustrates the data flow and interactions necessary for efficient patient management and service access.

## 8. Entity Relationship Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/Database%20ER%20diagram%20(crow's%20foot).png)

**Textual Description:** This ER Diagram shows how the data in our system is stored and how various models relate to each other. Each entity shows its primary key indicated with a "PK" and attributes that have foreign key associations are indicated by a "FK". Each entity has various relationships to one another which are displayed in crow's foot notation between entities' foreign and primary keys. Each relationship is also briefly described in the diagram of how each entity relates to on another (i.e App Admin "IS A" User or Patient "HAS A" ER Request)

## 9. Component Diagram

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/component_diagram/plantuml.png)

**Textual Description:** This diagram shows the components of the GUI, Server, and Databases, and how they interact with each other.\
The three user dashboards can send requests to the RequestHandler, which delegates tasks to the two Controllers. These can update and lookup data directly to and from their respective databases.\
The Login page can authenticate with the AuthHandler, which can read from the Credentials database.

## 10. Deployment Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/Deployment.png)

**Textual Description:** This diagram displays how the Virtual ER system's software and hardware interacts within the system. The components include the patients connection (web browser), the Virtual ER server (include the questionnaire and the real-time status update service), and the ER system (includes the actor's dashboards). The virtual ER server can connect the patient to the appropriate line (emergency or nurse).

## 11. Contributions

### Sam
- Built the Healthcare Professional page for our web application (accessible in our main repo code and shown in lab demo)
- Doctor sequence diagram
- Healthcare Professional state diagram (labeled doctor, but goes through the UI states as that is what I worked on)
- Activity diagram
- Textual descriptions for those sections
- Incremental Construction page

### Brandon
- Doctor, Nurse, Patient, IT Administrator, and ER Receptionist collaboration diagrams and textual description
- Nurse sequence diagram and textual description
- Nurse state diagram and textual description
- Deployment diagram and textual description

### Menoa
- Level 0 DFD Diagram
- Level 1 DFD Diagram
- ER Staff Sequence and State diagrams
- All according textual descriptions

### Rafael
- Next.js setup
- Built the Login page for our web app
- Patient state and sequence diagram + textual descriptions
- Component diagram + textual description

### Matt
- Class Diagram and textual description
- App Admin Sequence Diagram and textual description
- App Admin State Model and textual description
- ER Diagram and textual description
- Research and implementation of SHAD CN Component Library
- Developed Admin Dashboard on Next.JS App demoed during the Lab session
