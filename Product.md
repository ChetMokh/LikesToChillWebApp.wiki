	
**Final Product**:
The completion of the final project goals from the original project proposal is assessed as a percentage, calculated as the aggregate project value of the goals that were met relative to the total value of all the goals from the proposal, taking into account goals that were partially met and adding the value of any project outcomes in excess of the stated goals. 120 points if percentage is above 80; 0 points if percentage is below 20; otherwise points = 1.5 x percentage.

Our final product did not accomplish everything we originally set out to do. Originally, we intended for users to add songs to their Like Bucket in addition to movies. We also were unable to implement the match users algorithm, and with it, the chat functionality.

However, we were able to accomplish most of what we set out to do, and that was take technologies we haven't used before, and implement them into Android and Amazon.

* Log in with Facebook
* Auto populate the Update Profile form with information from Facebook
* IMDb did not have an open API, so we used OMDb for movies
* Users can search, add, and remove movies from their Likes
* The WebApp is successfully deployed on Amazon Web Service
* Android successfully talks to the WebApp to add users, check existing users, as well as add and remove likes.
* The main activity was ready for the matches to be implemented.

1. Login API - 100

2. MySQL database - 100

3. Maven WebApp - 100

4. WebApp on Amazon - 100

5. Android - 80

6. OMDB - 100

7. Matches/Chat - 0

Total: 580/700 = 82.85%




    
**Midpoint Product**: Did the team meet the midpoint goals from the project proposal? The team should self-assess a percentage, calculated as the aggregate project value of the goals that were met, the (less than 100%) value of goals that were partially met, and the value of outcome in excess of the stated goals. The self-assessed percentage may be reevaluated during grading.

Our product did not meet the midpoint goals. An amount of time was spent researching different technologies. We were originally set to implement Google Firebase, however, this was outside the requirements of the project and we had to switch to a different database. Our team then considered DynamoDB as our database, however, for our project, we needed a relational database. We all settled on MySQL.

With our database technology chosen, our team was able to finish the creation and deployment of a database.

For the Android side of our project, most of our time was spent implementing the Facebook API. We currently have the activities implemented for Login, and Update Profile, which are two out of three activities required for our midpoint milestone. We were not able to accomplish adding Movies to the user's "Like Bucket." However, we agreed that implementing the API would be easier for our next sprint, as connecting the Android app to the Webapp was more important.

OMDB was also researched, but due to time constrains, we focused on Facebook API so users may log in.

Our webapp has been successfully created and deployed. We  created the POJOs (Plain Old Java Object) and DAO (Data Access Objects) as well as our Rest Api resources. The user resources is ready and about 90% done. The project is also ready for the new methods and resources.
Database connection and Webapp are live and we can read, add and update our database from the webapp and soon from the application.
Both mySQL database and the Maven + Jersey webapp are live and running on AWS. Both interacting to each other smoothly 

The only thing we have left for WebApp is to finish our REST API. However, we were able to hit our midpoint goal of creating a REST to create a profile.

Testing was set up with CircleCi and Phabricator. Unfortunately we weren't able to implement many tests due to the crunch to set up the Android and WebApp.

User matches was put on hold. We decided that this was more of a second milestone and not a midpoint milestone after breaking down and understanding the amount of work we would need to put in. Therefore, early on, we altered the Milestone Goal to not include user matching.

Breakdown of the goals as follows. Each goal out of 100 possible points.

1. Login API - 90

2. MySQL database - 100

3. Maven WebApp - 100

4. WebApp on Amazon - 100

5. Android - 70

6. OMDB - 15

7. Matches - N/A

Total: 475 out of 600. Approximately 79.2% of our Midpoint Milestone Goals.