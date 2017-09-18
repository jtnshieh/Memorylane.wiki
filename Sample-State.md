Sample State

    {
     entities: {
        posts: {
            1: {
               id: 1,
               caption: "bluebirds like blueberries",
               author_id: 11,
               image_name: "dinosaur.jpg",
               likes: 30,
                // current_user_likes allows us to know whether to post or delete a user's like!
                current_user_likes: false
            },
       },
       users: {
          11: {
              id: 11,
              username: "blue_macaw",
              img_name: "bird.jpg",
              // followed allows us to know whether to post or delete a user's follow!
              followed: true
          },
       },
       comments: {
          3: {
              id: 3,
              author_id: 12,
              body: "I love birds."
          },
       },
     },
     errors: {
        login: ["Incorrect username/password combination"],
        chirpForm: ["Chirp body cannot be blank"],
     },
     session: {
        currentUser: {
             id: 57,
             username: "blue_hawk",
             img_name: "bird.jpg"
        }
     }
   }