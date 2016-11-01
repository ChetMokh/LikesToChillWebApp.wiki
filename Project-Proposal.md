## Short Project Description

Users can match up with other users who have similar likes.
User Features

    There are online databases for movies and music that a user can search through
    The user will select the music and movies they like and add it to their profile
    The user will log in using their Facebook account
    Once the user has put in their likes, they will begin matching with other users of similar likes
    The user will match with another and be given the option to converse

## 1. Functionality:

Users log in through Facebook login API and get matched with users that have similar likes of movies and music from Facebook. The user will be presented a picture of another matched user and is able to swipe left if they do not have interest in starting a conversation. If the user wants to start a conversation he/she swipes right to inform the opposing party that they wish to request a conversation together.
## 2. Technologies:

The project will be built using MySQL databases, jquery, java, Android, and hosted on Amazon Web Services. The Android application will serve as the user interface for the project.
## 3. Technical scope:

The project will use a few APIs in it’s programming. Facebook API would be used to create and login to profiles on the app. We would gather the user’s name, musical and movies likes. For a list of movies, we would call on the IMDB API. The user will type in a movie name and a list will generate for possible matches. For music, we will use the Spotify API to return a list of music based on track title, artist, or album, and the user would select the appropriate matches.

We will host the database on Amazon Web Services. The application will be built using Android Studio.
## 4. Project goals:

A user can log in to the application A user can generate a list of music A user can generate a list of movies A user can select and add music to their Likes Bucket A user can select and add movies to their Likes Bucket The application will find similarities between users in the database The application will give the user a list of people who have similar tastes A user can swipe left to ignore a match A user can swipe right to accept a match A user can converse with a match
## 5. Midpoint milestone goals:

A user can log in to the application - We should have the ability to log into the application using Facebook. This requires the user information to be stored on the SQL database A user can generate a list of music and movies - We will need to have the API implemented in the back end. Having the API's run in the backed will alleviate stress on the phone application. A user can select and add music and movies to their Likes Bucket - After getting the user's likes, we need to store the information on their database.
## 6. Flexibility:

If we are running behind schedule, we can create a list of potential matches, rather than showing each person individually and swiping yes or no. We can also defer the OMDB API to the next milestone as getting the Facebook API and creating a User is priority.

If we are running ahead of schedule, we can implement a map API that gives the option to show the other user their locations.