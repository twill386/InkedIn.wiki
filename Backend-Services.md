# Authentication

### Firebase Authentication
* The app uses firebase authentication using email and password combination for creating new user documents and as well as verifying that a user exists within our database. 

* Our app requires the password to be atleast 6 characters to ensure a strong password. 

# Database Security

### Firebase Firestore 
* The app's database is entirely managed through firebase firestore. There are three collections: artist flash post, artist portfolio post, and users. For the artists flash post and artist portfolio post, only users who have the "business account" boolean set to true are allowed to read, write, and edit the documents. The users collection on the other hand, only authenticated users can read, write, and delete documents. 

# Analytics/Metrics

### Firebase analytics metrics are collected in order to gauge user satisfaction, feedback, and improvement recommendations. 
* Please refer to our [Metrics section](https://github.com/twilltheslainshepard/InkedIn/wiki/Metrics) for a more detailed explanation on how we collect data. 
