# 1. Strategy Pattern
## Description
The strategy pattern is a behavioural design pattern, meaning it is concerned with algorithms and the assignment of responsibilities between objects. It generally involves selecting an algorithms behaviour at runtime. It defines a group of interchangeable algorithms, encapsulates them, and allows the client to choose which algorithm to choose without changing the context in which the algorithm is used. In the context of a web-based application with various levels of privilege, sensitive data, user types, and different workflows and responsibilities for those user types, the strategy pattern seemed like a good fit to implement with our system.
## Design and Implementation
In our implementation, we have chosen to implement the strategy design pattern with how we display patient information and the add patient form based on user roles on the healthcare professional page. We have defined different workflows, or strategies, based on the role of the user that has logged in for rendering the patient management interface. Instead of having a single implementation that handles all cases, the logic is decided by the client which algorithm is run depending on the user type. This means that on runtime the function calls that load the webpage are dependent on one of the three distinct classes: doctors, nurses, or ER receptionists. These can be easily swapped out by running a check on the user type of the currently logged in user. While the full implementation is unfinished, for the time being the user type can be gathered from our Header component, as the component is fed in the user type so that it can display it in the title bar at the top of our application. When the Page component is initialized or updated, it can check this in order to determine which strategy to use and set the appropriate state for rendering. This is done through the isReceptionist and setIsReceptionist useState which check for user type on page updates via a useEffect method shown in figure 1.1. Then, when the display is being rendered, there is a check for this isReceptionist state that decides whether or not to display the add patient form which is shown in figure 1.2. Finally, the webpage view for a receptionist is shown in figure 1.3 with the add patient form loaded, and the view for a doctor is shown in figure 1.4 with no add patient form. Once we have our user types fully implemented, the app will simply check the current user type in order to decide what to display.

![image](https://github.com/user-attachments/assets/24327936-9d85-4e2d-9c0a-c460173510d9) <br>

Figure 1.1 - Use Effect for User Type Check <br>

![image](https://github.com/user-attachments/assets/bb9b3171-087e-431e-8b35-2f513d6f14dd) <br>

Figure 1.2 - Display Form Receptionist Check <br>

![image](https://github.com/user-attachments/assets/505ce951-8912-4b60-9ba7-dee75f42394d) <br>

Figure 1.3 - Receptionist View With Add Patient Form <br>

![image](https://github.com/user-attachments/assets/cba9c84d-c045-4074-b7d8-c6a69c39e4df) <br>

Figure 1.4 - Doctor View With No Add Patient Form <be>

# 2. Adapter Pattern
## Description
The adapter pattern is a structural design pattern that serves as a bridge to connect two interfaces. This pattern contains 4 main components:
- **Client:** The code that interacts with objects defined by the target interface
- **Adapter:** The “middle-man” or “bridge” that aligns the data between the client and the adaptee.
- **Adaptee:** The class or data structure with the incompatible interface that the adapter needs to adjust to match the client.
- **Target Interface:** The interface the client requires to which the adapter must convert the data to or from.
The adapter pattern not only improves the communication between the client and the adaptee but also increases the readability and maintainability of the code. It does this by keeping the code loosely coupled so that if changes need to be made on the client or adaptee, only one side needs to be changed rather than a whole overhaul of the code.
## Design and Implementation
In our implementation, the adapter design pattern is used in the communication between the clientside forms and the serverside database which stores the data. Shown below are the 4 main components of the adapter pattern and where they are implemented in our code.
- **Client:** The frontend forms filled out by our users such as the “add ER” form on the admin panel.
- **Adapter:** The API framework provided by nextjs which lets us make REST calls from our client, handle the data to adapt to our database, and then make another request to the server to store this data.
- **Adaptee:** The singleton JSON database we’ve implemented.
- **Target Interface:** The interface we’ve defined in `interfaces/index.js` which the client requires. (Figure 2.1)

Setting up this pattern reduced the chance of bugs in our data flow as we can ensure the data is of the correct type and matches with the interface at various steps in the process. It has also made our system much more scalable if we need to pivot to a cloud database in the future, we wouldn’t need to chance any of the clientside code, only the adapter, saving us time and resources.

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/Matt%20Code/Interfaces.png) <br>
Figure 2.1 - Target Interfaces for various data models <br>

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/Matt%20Code/PostER.png) <br>
Figure 2.2 - Adapter that receives a PostObject of the Target Interface from the client and then adapts it to send to the database <br>


# 3. Singleton Pattern
## Description
The goal of the singleton design pattern is to make sure there is a single instance, and that it is able to be accessed easily in the application. In the project the singleton is done using three files:
- **Ping:** The ping file pings the database to ensure that it is accessible, and to make sure it has one instance.
- **Heartbeat:** The heartbeat file uses the ping feature to repeatedly ping the database to simulate a heartbeat.
- **Singleton (main):** The singleton file uses the ping and heartbeat files to check the database.

Some benefits of the singleton pattern include; making sure the database has one consistent instance, and it helps to prevent a ton of instances of the database being generated, which helps save memory. 
## Design and Implementation
The following figures show the code for the singleton pattern and them pinging the database and simulating it's heartbeat:

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/Brandon%20Code/Ping.png) <br>
Figure 3.1 -  Code to ping the database

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/Brandon%20Code/Heartbeat.png) <br>
Figure 3.2 -  Code to simulate the heartbeat

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/Brandon%20Code/Singleton.png) <br>
Figure 3.3 -  Driver for ping and heartbeat

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/Brandon%20Code/test.png) <br>
Figure 3.4 -  Showing the database being pinged, and it's heartbeat being simulated
