# Authentication

### Firebase Authentication
* The app uses firebase authentication using email and password combination for creating new user documents and as well as verifying that a user exists within our database. 

* Our app requires the password to be atleast 6 characters to ensure a strong password. 

# Database Security

### Firebase Firestore 
* The app's database is entirely managed through firebase firestore. There are three collections: artist flash post, artist portfolio post, and users. For the artists flash post and artist portfolio post, only users who have the "business account" boolean set to true are allowed to read, write, and edit the documents. The users collection on the other hand, only authenticated users can read, write, and delete documents. 

# Cloud Functions
### Overview of Cloud Functions for Email Notifications
In our application, we leverage Cloud Functions to automate the process of sending transactional emails to users and artists. These emails serve as key notifications for events such as appointment confirmations and successful account creation. 

### Key Cloud Functions Used

* Send Appointment Confirmation Email
This function is triggered when a user books an appointment with an artist. The email is automatically sent to both the user and the artist, confirming the details of the scheduled appointment.

* Send Account Creation Success Email
When a user successfully creates an account, this function is triggered to send a welcome email, thanking them for signing up and providing important details regarding their account.

### Triggers

Cloud Functions in our system are triggered by events in the application. The triggers include:
HTTP Trigger: An HTTP request is issued to execute the API call when a user completes a sign up form or books an appointment.



# Analytics/Metrics

### Firebase analytics metrics are collected in order to gauge user satisfaction, feedback, and improvement recommendations. 
* Please refer to our [Metrics section](https://github.com/twilltheslainshepard/InkedIn/wiki/Metrics) for a more detailed explanation on how we collect data. 
