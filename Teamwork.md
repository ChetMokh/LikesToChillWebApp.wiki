**Teamwork**: communication (wiki), planning and task tracking (Pivotal Tracker = PT), balanced contributions


Nearly all of our communication has been through Facebook chat and the Facebook group.
All relevant timelines, links, meeting notes, and research was posted to the Facebook group.
We have met mostly on Sundays with few exceptions. If Sunday was unavailable, we met through smaller increments through the week.

Our [Pivotal Tracker Project](https://www.pivotaltracker.com/n/projects/1864275).

Our [Facebook Group](https://www.facebook.com/groups/118713928584644/).

# September 25th meeting notes
4 hours.
Wireframes were created. We discussed the database layout and attributes.
Please see Design for wireframe and database layouts.
Team also discussed the java object models and model classes.
Hierarchy diagram was also built and discussed. 

# October 9th meeting notes
3 hours.
Learning how to set up DynamoDB and create tables/add user data. Data was successfully added to Sean's AWS account.
We also talked about use of Google Firebase instead of DynamoDB and AWS, we agreed to read and research about it to be able to decide.

# October 12th meeting notes
2 hours.
Everyone came back with DynamoDB experience. Discussed how to implement DynamoDB into our database designs.
We decided against use of Firebase because Dr. Lassen requires AWS as backend host.

# October 17th meeting notes
2 hours.
Decided to abandon NoSQL for MySQL since everyone is already familiar with MySQL. Created User table on AWS. Revised database tables to fit current plans. Research for GSON and RetroFit assigned and started.
Deployed mySQL database to AWS RDS server and tested the connection.
Worked on the Maven + Jersey Rest Api and how we can build the backend. 
Connected the web app to the RDS mySQL successfully using JDBC library.

# October 23rd meeting notes
5 hours.
Went over current sprint, midpoint milestone goals, and next Sprint. 
Sean and Arash worked on the web app, getting the database to add new users and update user info. 
Brian and Peter worked on Facebook login and the Android User profile.

# November 26th meeting notes
5 hours.
Passing user id through intents and got okhttp to work with about half of the needed activities, finished updateProfile activity.

# December 1st meeting notes
6 hours. 
Connected all Android activities, made sure that returning users were sent to the home page after login instead of the create new user page, UI updates, ManageLikes and SearchForMovies activities completed, and worked on Facebook presentation.