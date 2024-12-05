![InkedIn logo](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/placeholder_logo.jpg)

# InkedIn

## What is InkedIn?

InkedIn is a mobile app designed to help people find tattoo artists who are currently available for walk-ins or same-day appointments. The platform displays 
artists who have their status set to “available” making it easy for users to find and book a tattoo artist in real time. User’s can view artists' portfolio, 
their flash pieces, to get inspiration for a spontaneous tattoo. With InkedIn, getting a convenient, spontaneous, and hassle free tattoo has never been easier.

## Features

### User side features: 
* view artist availability
* browse pieces from various artists
* save pieces into their own profile
* book appointments with the artist they choose
* leave reviews after appointments
* search artist feature

### Artist side features:
* upload/delete images to flash pieces
* upload/delete images to portfolio
* toggle instant availability on/off
* set availability times
* cancel appointments

## Technologies used

* Google Firebase
* Google firestore
* Google A/B Testing
* Google authentication
* Google events
* Flutter/FlutterFlow

# Architecture
* 
### Architecture Diagram
![Architecture diagram](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/arch1.1.png)
### Frontend Architecture
![Front end diagram](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/arch2.png)
### Backend Architecture
![back end diagram](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/arch3.png)

# UX flow
* The app has 12 in total, that includes, user profile, user settings, artist display page, artist profile, artist settings, business account setup, log in page, sign up page, user account set up, post page, and lastly, an explore page. 
* The user is prompted with a sign up page where an email field, two password fields, and a check box that identifies if a user is an artist or not. At the bottom of the page is a link where a user can log in if they already have an account. Once the user has filled out the fields, they can click the "sign up button". Once the sign up button is clicked, the user's information is sent to a firebase for authentication. If the authentication is successful, the user is redirected based on their role. Regular users are sent directly to the Explore page, where they can view posts, click on them to see details, and access the booking information of the poster. If the user is an artist, they are redirected to an onboarding page where they must input additional information, including their business name, business address, birth date, and tattoo license.

* On the Explore page, users can view posts, click on them, and interact with posters by viewing their profiles and booking details. Artists have enhanced functionality within the application. They can toggle an "Available for Immediate Booking" option to indicate their availability and upload flash pieces or portfolio items, which are stored securely on Firebase. These pieces are then displayed on their profiles for other users to view. Additionally, artists can manage their schedules by reviewing upcoming appointments directly within the platform

### Wireframes:
![wireframe](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/sketch/visual1.png)
![wireframe](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/sketch/visual2.png)
![wireframe](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/sketch/visual3.png)
![wireframe](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/sketch/visual4.png)

### Flowchart
![Flowchart.008.png](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/Flowchart.008.png)

# Database schema
![databaseSchema](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/DS.001.png)
### Collections and Documents

* The regular user's collection has two parts which is business and regular user. Each part is distinguished by the account type field. Apart from that, the collections have uniform fields which are: address, birthday, created time, display name, email, photo url, and uid. The regular user's collection is stand alone, it does not tie with other collections. 

* The user collection that is set to a  collection has two other collections that tie to it. Starting with the flash post collection which involves the user's uid since each artist can create a post which directly relates back to their uid. The same premise is applied with the artist's portfolio post collection. 

### JSON Schema
* Regular account JSON schema: [Regular Schema](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/JSON/userSchema.rtf)
* Business account JSON schema: [Business account Schema](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/JSON/businessSchema.rtf)

#Metrics
* Metric 1 (Happiness) - Firestore database will be used to store user feedback such as ratings and reviews as well as tracking user actions like bookings and survey responses through google analytics.
* Metric 2 (Engagement) - Google Analytics via Firebase, see how long people spend on explore page and track general data using it.
* Metric 3 (Adoption) - We will use a variable to keep track of whether users click "Book" or not within the first 3 days of creating an account. We can possibly use Google analytics to see how many downloads we are getting over time.
* Metric 4 (Retention) - We will keep track of a user variable that logs how many times a user clicks "Book". We will also do the same for when a user logs in through Firebase authentication.
* Metric 5 (Task Success) - Implement event tracking within firebase to moniter successful bookings and error-free navigating through the booking process (golden process).


![Heart Frame Work](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/test/Untitled.001.png)

#Back End Services
