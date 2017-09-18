
## **Component Hierarchy**

**Functional Component Hierarchy**

* Root
    * App
        * NavBar
        * MainPage
        * Footer

**NavBar**

* NavBar
   * Components:
      * SessionButtonsContainer + SessionButtons
          * State: session

**Session**
* SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
         * State: errors.login

**Images**
* PostIndexContainer + PostIndex
   * Route: /#/dashboard
   * State: posts, users, comments
   * Components:
      * PostIndexItem
         * State: posts[:id], users[:id]
      * CommentIndexItem
         * State: comments[:id], users[:id]

* ProfileIndexContainer + PostIndex
   * Route: /#/users/:userId
   * State: posts, users
   * Components:
      * PostIndexItem
         * State: posts[:id], users[:id]

* PostShowContainer + PostShow
   * Route: /#/posts/:postId
   * State: posts[:id], users[:id], comments[:id]

* PostFormContainer + PostForm
   * Route: /#/posts/new
   * State: errors.postForm
