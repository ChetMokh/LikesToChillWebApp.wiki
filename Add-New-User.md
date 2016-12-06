**Add new user**
----
This REST API is designed to receive and response to Likes To Chill Android App requests for different functionalities like adding, deleting and getting users, movies and conversations.

<_Add new user._>

* **URL**

  `/users/addUser`

* **Method:**
 
  `POST`

* **Data Params:**

```
 user: {
          "fName": [String],
          "lName": [String],
          "userId": [String],
          "userAbout": [String],
          "userDOB": [String],
          "userEmail": [String],
          "userGender": [String],
          "userLocation": [Int]
  }
```

* **Success Response:**
  
  <_Returns a JSON of new user added to the system._>

  * **Code:** 200 <br />
  * **Content:** 

```
{
   "id":"1146733445743",
   "first_name":"Sean",
   "last_name":"O'Fallon",
   "email":"sofallon@email.com",
   "gender":"male"
}
```