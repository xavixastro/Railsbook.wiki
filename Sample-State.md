```javascript
{
  entities: {
    profiles: {
      1: {
        id: 1
        ownerId: 1,
        currentCity: "San Francisco",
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
        profileId: 1,  
        authorId: 1,
        content: "This is my first post!",
        commentIds: [1, 2],
        likeIds: []
      },
      2: {
        id: 2,
        profileId: 1,  
        authorId: 2,
        content: "Happy birthday John!",
        commentIds: [],
        likeIds: [1] 
      }
      3: {
        id: 3,
        profileId: 1,  
        authorId: 3,
        content: "I like your profile!",
        commentIds: [3],
        likeIds: [2, 3] 
      }
    },
    comments: {
      1: {
        id: 1,
        postId: 1,
        userId: 2,
        content: "Welcome to Railsbook!"
      },
      2: {
        id: 2,
        postId: 1,
        userId: 3,
        content: "Call me ASAP"
      }
      3: {
        id: 1,
        postId: 3,
        userId: 1,
        content: "Thank you!"
      }
    },
    likes: {
      1: {
        id: 1
        postId: 2,
        userId: 1,
      },
      2: {
        id: 2,
        postId: 3,
        userId: 1,
      }
      3: {
        id: 3,
        postId: 3,
        userId: 2,
      }
    },
    users: {
      1: {
        id: 1,
        email: "john@aa.io",
        firstName: "John",
        lastName: "Snow",
        birthdate: "1995-04-22",
        genre: "male"
      },
      2: {
        id: 2,
        email: "arya@aa.io",
        firstName: "Arya",
        lastName: "Stark",
        birthdate: "2000-11-05",
        genre: "female"
      }
      3: {
        id: 3,
        email: "cersei@aa.io",
        firstName: "Cersei",
        lastName: "Lannister",
        birthdate: "1980-06-17",
        genre: "female"
      }
    },
    friendships: {
      1: {
        userAId: 1,
        userBId: 2
      }
    },
    requests: {
      1: {
        userId: 1,
        requesterId: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    posts: ["Content cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```