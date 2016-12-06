
## WebApp
We created a lot of tests to make sure that our webapp is functional and tested for deployment.
We used unit tests to make sure our POJO classes are working and nothing is wrong with the webapp.
We also developed number of integration test to test every line of our code and make sure all different parts of the system works. Also testing all communications between database and the webapp.

[Unit Tests] (https://github.com/ChetMokh/LikesToChillWebApp/blob/master/src/test/java/softwareEngineering/LikesToChillWebApp/Unit/Test/ModelUnitTest.java)

[Integration Tests]
(https://github.com/ChetMokh/LikesToChillWebApp/tree/master/src/test/java/softwareEngineering/LikesToChillWebApp/Integration/Test)

We are using Circle Ci for continuous integration and deployment.
[Check Circle Ci here](https://circleci.com/gh/ChetMokh/LikesToChillWebApp/tree/master)

We are also using CodeCov for test code coverage.
[Check CodeCov here](https://codecov.io/gh/ChetMokh/LikesToChillWebApp)


***

## Android App
We were able to fix the [CircleCi](https://circleci.com/gh/BRX0102/L2CAndroid) integration as well as [CodeCov](https://codecov.io/gh/BRX0102/L2CAndroid)
The Android app is currently testing the creation of the User profile. We currently have it set up to create a user on the local Android machine. The test checks to see if it is able to make a User with the default parameters: ID, First Name, Last Name, Zip Code, Email, Gender, Date of Birth, and About Profile. This user class was used on the local MySQLiteHelper database used to hold all user profile's loaded on to the device, as well as, what would have been, the matched profiles.

We had to create two user classes, as OKHTTP did not agree with the original User class. We are planning to merge both as soon as possible. The second user class, also has it's default parameters tested as well: ID, First Name, Last Name, Zip Code, Email, Gender, Date of Birth, and About Profile. This class was used to create a new profile on the Web App as well as check to see if the user exists in the database as well. 

Finally, we have the Movie class that was tested. The class had it's Movie Title, and userId, as well as it's getters and setters tested. This class was used to send and retrieve movie information from the WebApp database. 

Unfortunately we weren't able to get CodeCov to recognize UI testing as CodeCov doesn't like espresso tests. The testing we used had to go through JUnit tests, but this wouldn't let us test the UI correctly. In order to test the UI, the app would have to run and then emulate usage. We stuck with what would be counted on CodeCov.