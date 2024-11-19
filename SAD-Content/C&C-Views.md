## 1. OPC C&C View

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_4/SAD-Diagrams/OPCC&CView.png)


## 2. Element Catalog for OPC C&C View

## Actors

### **Consumer**
- Represents the end user interacting with the website.
- Accesses the **Next.js Frontend** through a web browser.

## Components

### **Live Website**

#### **Next.js Frontend**
- Handles the user interface and interactions with the consumer.
- Sends HTTP requests to the **Web Server** to fetch and display data.
  
#### **Web Server**
- Manages incoming HTTP requests from the **Next.js Frontend**.
- Forwards requests to the **Request Processor** for further handling.

#### **Request Processor**
- Processes the requests sent by the **Next.js Frontend**.
- Validates authentication via **Authentication Handler**.
- Retrieves application data through the **Data Fetcher**.
  
#### **Authentication Handler**
- Validates user authentication and authorization by querying the **Database**.

#### **Data Fetcher**
- Fetches application data from the **Database** based on the request from the **Request Processor**.

#### **Database**
- Stores user data and application data.
- Provides data to the **Request Processor** and **Data Fetcher**.

#### **Live Update Manager**
- Manages live updates in real-time.
- Sends periodic updates to the **Next.js Frontend** by checking the **Database** for changes.

#### **Database Sync Service**
- Responsible for polling the **Database** for updates.
- Ensures the **Live Update Manager** stays updated with the latest changes.

#### **External API Handler**
- Handles requests to third-party services and APIs.
- Fetches data from **Third-Party APIs** and returns it to the **Next.js Frontend**.

### **External Entities**

#### **Third-Party APIs**
- Represents external services that the website might integrate with.
- Communicates with the **External API Handler** to provide external data to the **Live Website**.

## Interactions

- **Consumer** interacts with the **Next.js Frontend** via their browser, which sends HTTP requests to the **Web Server**.
- The **Web Server** forwards requests to the **Request Processor**, which interacts with other components like the **Authentication Handler** and **Data Fetcher** to serve the requested data.
- **Live Update Manager** periodically checks the **Database** for new data, pushing live updates to the **Next.js Frontend**.
- The **External API Handler** fetches data from external **Third-Party APIs** and supplies it to the **Next.js Frontend**.
