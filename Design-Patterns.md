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

# 4. Iterator Pattern

## Description
The Iterator Pattern is a design pattern that provides a way to access elements of a collection sequentially without exposing the underlying representation of the collection. This pattern allows for traversing a data structure (like arrays, lists, trees, etc.) without the need for the client code to understand the details of the structure itself.

The key components of the Iterator Pattern are:

Iterator: An interface that defines methods for iterating over a collection. It usually includes methods for checking if more elements are available and for retrieving the next element.

Concrete Iterator: A class that implements the iterator interface and maintains the current position in the traversal of the collection.

Aggregate: An interface that defines a method for creating an iterator object.

Concrete Aggregate: A class that implements the aggregate interface and returns an instance of the concrete iterator.

The main advantage of the Iterator Pattern is that it decouples the iteration logic from the collection structure, promoting flexibility and allowing multiple ways to traverse a collection without changing its implementation.

## Design and Implementation

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/MenoaCode/Iterator%20Mapping.png)
![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/MenoaCode/Initial%20Iterator%20Setup.png)

In the PatientPage component, the Iterator Pattern is implemented to manage the iteration over a collection of emergency room (ER) objects fetched from an API. The component defines an interface, ER, which specifies the properties of each ER object, such as name, waitTime and condition. A generator function named ERIterator serves as the Concrete Iterator, allowing for sequential access to the ER objects within the ERs array. After the component fetches the ER data and populates the state, an instance of the iterator is created. The Array.from() method is then used to convert the iterator into an array, enabling straightforward rendering of the ER objects in the UI. This implementation effectively decouples the iteration logic from the underlying data structure, promoting flexibility and clarity within the code. The use of the Iterator Pattern simplifies the traversal of ER objects, making the component easier to maintain and adapt in the future.

# 5. Observer Pattern

## Description
The Observer pattern is a behavioural design pattern that aims to allow an entity to broadcast messages to other entities that have subscribed to the broadcast in a way that makes it easy for an entity to subscribe or unsubscribe.

The key components of the Observer pattern are:
- the Publisher, which send messages to the Subscribers
- the Subscribers, which listen for the Publisher and do something when they receive a message

We saw that this pattern would be a good fit for updating other healthcare professionals when one healthcare professional updates the queue.

## Design and Implementation
To implement the Observer pattern, we have decided to use Websockets to communicate between the client, the server, and many other clients. When one client updates the patient data, they send a `patient-change` message to the server, which then broadcasts the `update-patients` message to the other clients. Then these clients re-fetch the patient data. This happens without having to refresh the page. Clients can subscribe to this message just by listening for the `update-patents` message and defining some response to it, so this is an example of the Observer pattern.

Socket setup on client
```
useEffect(() => {
        const socketInitializer = async () => {
            await fetch('/api/socket');
            socket = io();

            socket.on('connect', () => {
                console.log('connected')
            })

            socket.on('update-patients', updatePatients => {
                setPostingData(true);
                setPostingData(false); // trigger a re-fetch
            })
        }

        socketInitializer()
    }, []);
```

Notify other clients when a change is made
```
socket.emit('patient-change', updatedPatients);
```

Server-side support
```
import { Server } from "socket.io";

export default function handler(req, res) {
    if (res.socket?.server.io) {
        console.log('Socket is already running')
    } else {
        console.log('Socket is initializing')
        const io = new Server(res.socket.server)
        res.socket.server.io = io

        io.on('connection', socket => {
            socket.on('patient-change', updatedPatients => {
              socket.broadcast.emit('update-patients', updatedPatients)
            })
          })
    }
    res.end()
}
```