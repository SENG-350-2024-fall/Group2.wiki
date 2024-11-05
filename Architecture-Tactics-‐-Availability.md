This section covers the availability tactics that we have chosen to implement in our web application.

# 1. Exception Detection
## Tactic Criteria
There are 5 main criteria that we chose to evaluate whether exception detection was being done thoroughly on the healthcare professional page. 
- Error Handling Strategy (Is there a well-defined strategy for handling exceptions?)
- Granularity of Exception Detection (Are the exceptions being detected at the right level?)
- Performance Impact (Is there a noticeable dip in performance when exceptions occur, or in testing for them?)
- Validation (Is there a proper testing strategy to find these exceptions?)
- Customization (Can the exception detection settings be easily configured?)
## Design and Implementation
Our implementation meets all of the tactic criteria that we have come up with for detecting exceptions. Our error handling strategy involves using try catch blocks around all of our data read calls to our JSON database. Figure 1 shows one code snippet for the healthcare professional page, which is one of several that incorporate this style of exception detection. The strategy for handling exceptions that we have decided on is having the pages make API calls to our adapter that fetches data from the database within a try-catch block. The exceptions in our case should be checked at the page level rather than the API level as the adapter should be modifiable should we change our database implementation down the road. It is up to our app to check that it received data with the call and that the data is what it is expecting. Should an error occur in creating patient objects from the data that is returned, or the API fail to fetch the data, the page will continue operation with the current list. This functionality allows it to meet our first two criteria. After adding the error detection, we saw no noticeable dip in performance, so that criteria is also met. We are able to validate our strategy and implementation by turning off the database or changing its values manually to be faulty. Finally, we are able to add or remove extra code to our exception detection, so if it highly configurable. Our implementation thus meets our criteria and can move on to testing. 

![image](https://github.com/user-attachments/assets/37811d45-8093-45a6-9cb2-09f850f9c1dd) <br>
Figure 1 - Exception Detection Code
## Testing
In order to test our exception detection, we came up with some test cases that involved manipulating different patient data in our database, shutting the database off while the program is running, and recording the results. Adding this detection allowed our application to gracefully handle unexpected inputs and fetch errors, making for a better user experience, better uptime, and better data integrity. While not obviously related, in our application, data integrity and validation are in fact directly related to the system availability. Our system is not available if it crashes when faulty data is passed in or a fetch request fails, and if it is to prevent meaningless data, then it is not available either. Through manual data validation testing, we found that when our system detects these kinds of errors, the old data is kept on display, which seems like a good alternative until the problem can be investigated or the next fetch request can go through. This allows for full operational continuity which is vital in keeping our system available. The way these blocks are implemented also mean that the code can be easily modified while providing comprehensive exception detection when reading data. As we add more reading and writing to the database, we will continue to implement this kind of error detection to ensure that our system meets the availability quality attribute.

# 2. Ping
## Tactic Criteria
There are 3 main criteria we chose to evaluate whether pinging our database was implemented correctly.
- Utilizing the ping (Are we pinging the server at strategic areas of the code?)
- Accurate response (Does the ping response accurately communicate the status of our database?)
- Timely response (Are we receiving the ping fast enough?)

## Design and Implementation
To implement the ping, we added an API route `/api/ping` which then makes a request to our database and will verify the upstate of the database upon a 200-level response. If we receive an error from the database or no response in a predetermined amount of time, we return an error response to the client at which point the user will be notified of the connection loss to the database. 

## Testing
To test the implementation of our ping, we ran our clientside application without booting up the server which communicates with our database to test whether we would receive a 200 response from our ping. 

# 3. Heartbeat
## Tactic Criteria
We selected three main criteria to evaluate the correct implementation of the heartbeat mechanism:
Utilization of Heartbeat: Are we running the heartbeat check in strategic areas of the application to monitor availability effectively?
Accurate Status Reporting: Does the heartbeat accurately reflect the online status of the server?
Timeliness of Response: Is the heartbeat interval (currently set to 5 seconds) sufficient to provide timely status updates?

## Design and Implementation
To implement the heartbeat, we used JavaScript’s setInterval function, which pings the server every 5 seconds to log the server’s availability status to the console. The component includes logic to clear the heartbeat upon window unload, ensuring efficient resource use. By adding the heartbeat function within our header component, we ensure that availability is checked continuously while the application is active.

## Testing
To verify the heartbeat's functionality, we conducted the following tests:
Simulated Downtime: We ran the application without the server online to test if the heartbeat accurately detects and logs an offline status.
Response Timing: We monitored the intervals to confirm that the heartbeat executes every 5 seconds without delay.
Recovery Check: After re-establishing server connectivity, we verified that the heartbeat resumes normal operation, indicating online status in the console promptly.

# 4. Exception Prevention
## Tactic Criteria
For exception prevention to be implemented into our application we make sure that:
- User input is valid
- The data types are appropriate based on the input field
- The user receives friendly helpful feedback given incorrect inputs

These were the baseline for exception prevention involving user input. 

## Design and Implementation

We implemented this design pattern in multiple sections of our application, for succinctness I will show how exception prevention is implemented for our login-form.

Code showing use of the zod library to ensure valid email and password input:

![image](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/ErrorPreventionImages/ZodCorrectInputChecking.png) <br>

The code handling user level feedback:

![image](https://github.com/SENG-350-2024-fall/Group2/blob/main/milestone_3/ErrorPreventionImages/InvalidInputUserMessage.png) <br>

## Testing

To test the robustness of the login-form we utilized boundary testing on the password and email fields. This involved using password lengths less than 8, removing the required characters from the email field, attempting to login with no email/password, and attempting to login with very long strings. We also tested to make sure that the invalid input messages worked correctly and provided friendly and helpful input to the user. Finally, we ensured that the user was taken to the appropriate page after successfully logging in.

# 5. Redundant Spare (Backup Database)

## Tactic Criteria
The criteria for this tactic was for admins to be able to backup the database and replace the current database with the backup.

## Design and Implementation
Since we used a simple JSON database, backing up and restoring the database is as easy as copying and replacing the database file. We used the FS NPM package to do this.
```
import fs from 'fs';

export function backup() {
    fs.copyFile('db.json', 'backup.json', (err) => {
        if (err) throw err;
        console.log('Backup created');
    })
}

export function restore() {
    fs.copyFile('backup.json', 'db.json', (err) => {
        if (err) throw err;
        console.log('Backup restored');
    })
}
```

## Testing
To test that the backup and restore functioned correctly, we tested the backup function, then deleted the original database, then tested the restore function. We also tried making changes to the original database instead of deleting it before restoring it.