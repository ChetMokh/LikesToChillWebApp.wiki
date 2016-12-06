**Likes To Chill API Documentation**
----
This REST API is designed to receive and response to Likes To Chill Android App requests for different functionalities like adding, deleting and getting users, movies and conversations.

<_Show movies by UserId_>

* **URL**

  `/movies/{userId}`

* **Method:**
 
  `GET`

* **Required:**

  `userId = [int] `


* **Success Response:**
  
  <_Returns a JSON of movies from a specific User._>

  * **Code:** 200 <br />
  * **Content:** 
```
  {
        "MovieTitle": "Frozen",
        "userId": "1188444779945743"
  }
```
