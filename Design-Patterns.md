# 1. Strategy Pattern
## Description
The strategy pattern is a behavioural design pattern, meaning it is concerned with algorithms and the assignment of responsibilities between objects. It generally involves selecting an algorithms behaviour at runtime. It defines a group of interchangeable algorithms, encapsulates them, and allows the client to choose which algorithm to choose without changing the context in which the algorithm is used. In the context of a web-based application with various levels of privilege, sensitive data, user types, and different workflows and responsibilities for those user types, the strategy pattern seemed like a good fit to implement with our system.
## Design and Implementation
In our implementation, we have chosen to implement the strategy design pattern with how we display patient information and the add patient form based on user roles on the healthcare professional page. We have defined different workflows, or strategies, based on the role of the user that has logged in for rendering the patient management interface. Instead of having a single implementation that handles all cases, the logic is decided by the client which algorithm is run depending on the user type. This means that on runtime the function calls that load the webpage are dependent on one of the three distinct classes: doctors, nurses, or ER receptionists. These can be easily swapped out by running a check on the user type of the currently logged in user. While the full implementation is unfinished, for the time being the user type can be gathered from our Header component, as the component is fed in the user type so that it can display it in the title bar at the top of our application. When the Page component is initialized or updated, it can check this in order to determine which strategy to use and set the appropriate state for rendering. This is done through the isReceptionist and setIsReceptionist useState which check for user type on page updates via a useEffect method shown in figure 1. Then, when the display is being rendered, there is a check for this isReceptionist state that decides whether or not to display the add patient form which is shown in figure 2. Finally, the webpage view for a receptionist is shown in figure 3 with the add patient form loaded, and the view for a doctor is shown in figure 4 with no add patient form. Once we have our user types fully implemented, the app will simply check the current user type in order to decide what to display.

![image](https://github.com/user-attachments/assets/24327936-9d85-4e2d-9c0a-c460173510d9) <br>

Figure 1 - Use Effect for User Type Check <br>

![image](https://github.com/user-attachments/assets/bb9b3171-087e-431e-8b35-2f513d6f14dd) <br>

Figure 2 - Display Form Receptionist Check <br>

![image](https://github.com/user-attachments/assets/505ce951-8912-4b60-9ba7-dee75f42394d) <br>

Figure 3 - Receptionist View With Add Patient Form <br>

![image](https://github.com/user-attachments/assets/cba9c84d-c045-4074-b7d8-c6a69c39e4df) <br>

Figure 4 - Doctor View With No Add Patient Form <br>
