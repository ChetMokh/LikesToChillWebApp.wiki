**Add New Like**
----
This REST API is designed to receive and response to Likes To Chill Android App requests for different functionalities like adding, deleting and getting users, movies and conversations.

<_Add new like._>

* **URL**

  `/movies/addLike`

* **Method:**
 
  `POST`

* **Data Params:**

```
 movie: {
          "MovieTitle": [String],
          "userId": [String]
  }
```

* **Success Response:**

* **Code:**