# Mapping Between Modules View and C&C View

## Modules to Components

- Authentication for the login page (Module View) maps to the authentication handler (C&C View). This handles the validation of user credentials and roles.
- The admin dashboard (Manage Users) is used in the Next.js front end (C&C View). This module is managed through the web server.
- The patient dashboard (Manage Users) is used in the Next.js front end (C&C View). This module retrieves data here and handles it's interactions with the third party API's.
- The healthcare professional dashboard (Module View) is used in the Next.js front end (C&C View). This module uses the live update management component, where it updates in real time patient status.

## Additional Connections

- The style and UI components are shared across these modules.
- The ER API interacts with external services, using the web server and request processor.

# Mapping Between Modules View and Allocation View

- The authentication module, as well as the admin, patient, and healthcare professional modules use the Next.js application. Here they connect with the repository, and are hosted on the web server.
- The authentication handler and data fetcher use the database system, and the deployment server (Allocation View). 
- The live-update system and database service are available to both the module views and allocation views.

# Mapping Between C&C View and Allocation View

- The external API handler interacts with the third party APIs, this is mapped to the external communication service in the allocation view.
- The database is hosted on the database server, supporting the real-time updates for related components.
- The request processor, authentication handler, and data fetcher are accessed using the host web server.
- The front end for Next.js uses the host web server, where it interacts with the end-user.