### **Routes**

**API Endpoints**

# **`users`**
  * `POST /api/users` - sign up
  * `PATCH /api/users/:id` - edit user profile

# **`posts`**
  * `GET /api/posts` - returns relevant posts (filtered by data/params)
  * `GET /api/posts/:id` - returns post
  * `POST /api/posts` - creates a post
  * `PATCH /api/posts/:id` - edit a post
  * `DELETE /api/posts/:id` - remove a post

# **`comments`**
  * `GET /api/comments` - returns relevant comments (filtered by data/params)
  * `GET /api/comments/:id` - returns comment
  * `POST /api/comments` - creates a comment
  * `PATCH /api/comments/:id` - edit a comment
  * `DELETE /api/comments/:id` - remove a comment

# **`likes`**
  * `POST /api/likes/` - like a post
  * `DELETE /api/likes` - unlike a post (

# **`session`**
  * `POST /api/session` - login user
  * `DELETE /api/session` - logout user
______

# **Frontend Routes**

* `/login`
* `/signup`
* `/home` - homepage
* `/users/:userId` - user profile
* `/posts/new` - create a post
* `/posts/:postId` - post show
* `/posts/:postId/edit` - update a post

