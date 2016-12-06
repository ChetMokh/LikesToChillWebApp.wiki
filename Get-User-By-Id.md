**Likes To Chill API Documentation**
----
This REST API is designed to receive and response to Likes To Chill Android App requests for different functionalities like adding, deleting and getting users, movies and conversations.

<_Show user by Id_>

* **URL**

  `/users/{userId}`

* **Method:**
 
  `GET`

* **Required:**

  `userId = [int] `


* **Success Response:**
  
  <_Returns a JSON of specific user in the system._>

  * **Code:** 200 <br />
  * **Content:** 
```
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
```
