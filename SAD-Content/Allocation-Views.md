## 1. Deployement View

![](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_4/SAD-Diagrams/DeploymentView.png)

## 2. Key Stages in the Deployment Process

1. **Develop Next.js App**
   - The developer begins by building the Next.js application on their local machine. This involves writing code for various pages, components, and integrating features such as UI components, authentication, database handling, etc.

2. **Push Code to Repository**
   - Once the development work is complete or after significant updates, the developer pushes the code to a version control system like GitHub. This ensures that the code is securely stored, versioned, and ready for deployment.

3. **Trigger Build and Deploy**
   - After the code is pushed to the version control system, a **Build Server** is automatically triggered (through hooks or manual triggers). This build server is responsible for bundling the Next.js application, optimizing it for deployment, and creating the production-ready version of the app.

4. **Deploy to Hosting Platform**
   - The build server deploys the application to a **Deployment Server**. The deployment server is responsible for managing the infrastructure and ensuring the app is deployed to the appropriate hosting platform. (the hosting server is undecided in this case).

5. **Host Next.js App**
   - The **Host Web Server** (currently undecided) is responsible for serving the Next.js application to end users.

6. **Serve Website**
   - The **End User** accesses the website through their browser. The **Host Web Server** serves the application to the user's device, making the app publicly available and visible on the web.

7. **Check for Database Changes**
   - The **Host Web Server** regularly checks the **Database Server** for any updates or live changes that may have occurred. This ensures the application stays up-to-date with the latest data, providing real-time interactions or content for users.

8. **Communicate with External Services**
   - The **Host Web Server** communicates with external services that the application may depend on. These can include third-party APIs (e.g., for user authentication, email processing, or other business logic). This integration helps provide additional functionalities within the website.

9. **Display Live Content**
   - The **End User** interacts with the website and sees live, dynamic content. Any changes from the database or external services are reflected in real-time, providing a seamless experience. This could involve displaying updated user data, new content, or reacting to user actions in the app.

