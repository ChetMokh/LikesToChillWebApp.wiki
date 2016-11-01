**Testing**: especially unit tests, integration tests.

## WebApp
CircleCi is connected to the project but we need to develop the tests to be able to use the integration test.

## Android App
The Android app is currently testing the creation of the User profile. We currently have it set up to create a user on the local Android machine. The test checks to see if it is able to make a User with the default parameters: ID, First Name, Last Name, Zip Code, Email, Gender, Date of Birth, and About Profile.

Unfortunately, CircleCI doesn't seem to agree with the way the JUnit test is implemented. We will have to look into that during our next sprint. 