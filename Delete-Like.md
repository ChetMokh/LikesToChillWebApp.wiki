**Likes To Chill API Documentation**
----
This REST API is designed to receive and response to Likes To Chill Android App requests for different functionalities like adding, deleting and getting users, movies and conversations.

<_Delete Movie of User_>

* **URL**

  `/movies/deleteLike/{userId}/{movieTitle}`

* **Method:**
 
  `DELETE`

* **Required:**

  `userId = [String] 
   
   movieTitle = [String]`



* **Success Response:**
  
  <_Returns a JSON of movies from a specific User._>

  * **Code:** 200 <br />
  * **Content:** 
