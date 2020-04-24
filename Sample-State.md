```javascript
{
  entities: {
    profiles: {
      1: {
        id: 1
        owner_id: 1,
        current_city: "San Francisco",
        hometown: "San Jose",
        about: "Learning how to code",
        workplace: "Oracle",
        education: "UCSF",
        postIds: [1,2,3]
      },
    },
    posts: {
      1: {
        id: 1,
        profile_id: 1,  
        author_id: 1,
        content: "This is my first post!",
        commentIds: [1, 2],
        likeIds: []
      },
      2: {
        id: 2,
        profile_id: 1,  
        author_id: 2,
        content: "Happy birthday John!",
        commentIds: [],
        likeIds: [1] 
      }
      3: {
        id: 3,
        profile_id: 1,  
        author_id: 3,
        content: "I like your profile!",
        commentIds: [3],
        likeIds: [2, 3] 
      }
    },
    comments: {
      1: {
        id: 1,
        post_id: 1,
        user_id: 2,
        content: "Welcome to Railsbook!"
      },
      2: {
        id: 2,
        post_id: 1,
        user_id: 3,
        content: "Call me ASAP"
      }
      3: {
        id: 1,
        post_id: 3,
        user_id: 1,
        content: "Thank you!"
      }
    },
    likes: {
      1: {
        id: 1
        post_id: 2,
        user_id: 1,
      },
      2: {
        id: 2,
        post_id: 3,
        user_id: 1,
      }
      3: {
        id: 3,
        post_id: 3,
        user_id: 2,
      }
    },
    users: {
      1: {
        id: 1,
        email: "john@aa.io",
        first_name: "John",
        last_name: "Snow",
        birthdate: "1995-04-22",
        genre: "male"
      },
      2: {
        id: 2,
        email: "arya@aa.io",
        first_name: "Arya",
        last_name: "Stark",
        birthdate: "2000-11-05",
        genre: "female"
      }
      3: {
        id: 3,
        email: "cersei@aa.io",
        first_name: "Cersei",
        last_name: "Lannister",
        birthdate: "1980-06-17",
        genre: "female"
      }
    },
    friendships: {
      1: {
        userA_id: 1,
        userB_id: 2
      }
    },
    requests: {
      1: {
        user_id: 1,
        requester_id: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    posgtForm: ["Content cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```