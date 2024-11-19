## 1. Top Level Module Uses View

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_4/SAD-Diagrams/TopLevelModuleView.png)


### **Authentication Module**
- **Login Page**:
  - The page where users can log in to access their respective roles (Admin, Healthcare Professional, or Patient). It typically includes fields for username and password.
  
- **Auth Logic**:
  - The backend logic responsible for validating user credentials, authenticating the user, and determining their role. It handles session creation and token management.

### **Admin Module**
- **Admin Dashboard**:
  - A central page for administrators where they can manage and oversee various tasks related to the platform. This may include accessing user data, ER data, and more.

- **Manage Users**:
  - A section where admins can view, add, modify, or delete users, such as patients, healthcare professionals, and other admins. This page facilitates user management and role assignment.

### **Healthcare Professional Module**
- **Healthcare Professional Dashboard**:
  - The dashboard for healthcare professionals (e.g., doctors or nurses) to view and manage their patient list, appointments, and medical records. It provides access to the core functionalities specific to healthcare professionals.

### **Patient Module**
- **Patient Dashboard**:
  - The page where patients can manage their medical information, view past medical records, track appointments, and check their health status. It’s the primary interface for patients.

- **Nearby ERs**:
  - A page where patients can search for emergency rooms (ERs) nearby based on their current location or specified area. It may display ER availability, wait times, and other relevant details.

### **UI Components**
- **Header**:
  - The top section of the website, typically containing navigation links, branding, and user account options (e.g., log in/out, profile access). It is present across most pages for consistent navigation.

- **Buttons**:
  - Interactive elements used throughout the site for user actions such as submitting forms, navigating between pages, or confirming selections.

### **API Module**
- **User API**:
  - The backend service responsible for managing user-related data, such as registration, authentication, profile details, and role management. It communicates with the frontend to provide authentication and user-specific information.

- **ER API**:
  - A backend service that manages data related to emergency rooms, such as availability, location, and wait times. This API is used by patients to find nearby ERs.

### **Global Resources**
- **Global Styles**:
  - A collection of shared styles (CSS) used throughout the website to ensure consistent look and feel across pages. It includes things like typography, color schemes, and layout settings.
