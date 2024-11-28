This section is meant to outline our three major design and construction sprints and the development goals associated with each sprint. Major goals are included beneath each milestone to signify whether we are on pace to meet our goals for a complete application or not. All features that will be included are outlined here based on our design formulation in Milestone 1.

## Milestone 2 Goals
- Installation/setup of web application tools, deciding on UI component library (complete)
- Login/Logout Page (complete)
- Basic main page UI (complete)
- Healthcare Professional UI (complete)
- Admin page UI (complete)
- Patient page UI (complete)

## Milestone 2 Achieved
- Installation/setup of web application tools, deciding on UI component library
- Login/Logout Page
- Basic main page UI
- Healthcare Professional UI
- Admin page UI
- Patient page UI
- View Patient Queue

As of Milestone 2, we are making very strong progress and are on schedule if not slightly ahead. Our plan for Milestone 2 was to implement only the UI aspects of each page, but we have added some more basic functionality than that as well, including some of our buttons doing their intended functions. We have also started work on some Milestone 3 goals, including viewing the patient queue as a healthcare professional. For example, our header component has a logout button that redirects the user to the login page. Our code has been demonstrated in the lab already.

## Milestone 3 Goals
- Questionnaire (complete)
- Add/View/Edit/Remove ER Functionality (complete)
- Add/View/Edit/Remove User Functionality (complete)
- Send critical care notification button (not feasible)
- Unique permissions for each user type (complete)
- View current patient (complete)
- View Patient Queue (complete)

## Milestone 3 Achieved
- Questionnaire
- Add/View/Edit ER Functionality
- Add/View/Edit User Functionality
- View current patient info
- Unique permissions for each user type
- Remove from triage

Adding users to the database with a post request will continue to be worked on in the next milestone. As of now, receptionists can add users to the UI, but they are not actually added to the JSON database file.

## Milestone 4 Goals

Admin Features:
- Remove ER Functionality
- Remove User Functionality

HCP Features:
- View questionnaire results (Complete)
- Manage patients in triage (Complete)
- Add to triage (Complete)
- Remove from triage (complete)

Other:
- Register patient account (Complete)
- Update ER wait times (Complete)

## Milestone 4 Achieved

Admin Features:

HCP Features:
- View questionnaire results (now ER Requests)
- Manage patients in triage (Update SOI of patients in queue)
- Add to triage (triage ER Request)
- Remove from triage
- Add new ER Request

Other:
- Register new patient
- Update ER wait times (automatic, based on queue)

The database now records all CRUD operations.