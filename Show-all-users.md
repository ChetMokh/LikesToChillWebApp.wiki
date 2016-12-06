**Likes To CHill API Documentation**
----
This REST API is designed to receive and response to Likes To Chill Android App requests for different functionalities like adding, deleting and getting users, movies and conversations.

<_Show all users._>

* **URL**

  `/usres`

* **Method:**
 
  `GET`

* **Success Response:**
  
  <_Returns a JSON of all users in the system._>

  * **Code:** 200 <br />
  * **Content:** 

```
  {
          "fName": "Brian",
          "lName": "Rono",
          "userAbout": "123123",
          "userDOB": "25",
          "userEmail": "asddssd@gmail.com",
          "userGender": "Male",
          "userId": "10156528183324814",
          "userLocation": "95555"
  },
  {
        "fName": "Sean",
        "lName": "OFallon",
        "userAbout": "",
        "userDOB": "27",
        "userEmail": "ddd@gmail.com",
        "userGender": "Male",
        "userId": "1188444779945743",
        "userLocation": "93445"
  }
 