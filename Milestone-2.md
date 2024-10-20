## 1. Class Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/virtualER_ClassDiagram.png)

Textual Description for Class Model

## 3. Collaboration Models

**Note:** When each actor logs into the Virtual ER system, they are taken to their respective dashboards.

### i. Doctor Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationDoctor.png)

Textual description for doctor

### ii. Nurse Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationNurse.png)

Textual description for nurse

### iii. Patient Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationPatient.png)

Textual description for patient

### iv. App Administrator Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationITAdministrator.png)

Textual description for app administrator

### v. ER Receptionist Collaboration Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/collaborationERReceptionist.png)

Textual description for ER receptionist

## 4. Sequence Models

### i. App Admin - Add ER Sequence

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/admin_sequence.png)

Textual Description for Sequence Models

### ii. Nurse - Sequence

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/sequence_diagrams/sequenceNurse.png)

**Textual Description:** This diagram shows how the nurse actor interacts with the system. The nurse accesses their dashboard where they can view patient information, assess the patients condition, determine communication method for patient (not critical, emergency, or escalate).

## 6. State Models

### i. App Admin - Admin Dashboard State

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/admin_state.png)

Textual Description for State Models

### ii. Nurse - State

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/state_diagrams/stateNurse.png)

**Textual Description:** This diagram shows the process for the nurse navigating through the Virtual ER system; The nurse starts as idle, logs in, views patient queue, and handles the patient. 

## 8. Entity Relationship Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/MattDiagrams/Database%20ER%20diagram%20(crow's%20foot).png)

Textual Description for Entity Relationship Model

## 10. Deployment Model

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_2/Brandon_Diagrams/Deployment.png)

**Textual Description:** This diagram displays how the Virtual ER system's software and hardware interacts within the system. The components include the patients connection (web browser), the Virtual ER server (include the questionnaire and the real-time status update service), and the ER system (includes the actor's dashboards). The virtual ER server can connect the patient to the appropriate line (emergency or nurse).
