```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "john@aa.io",
        first_name: "John",
        last_name: "Snow",
        birthdate: "1995-04-22",
        genre: "male",
        postIds: [1,3],
        commentIds: [2, 5]
      },
      2: {
        id: 2,
        email: "arya@aa.io",
        first_name: "Arya",
        last_name: "Stark",
        birthdate: "2000-11-05",
        genre: "female",
        postIds: [5,6],
        commentIds: [1, 3]
      }
    },
    profiles: {
      1: {
        id: 1
        owner_id: 1,
        current_city: "San Francisco",
        hometown: "San Jose",
        about: "Learning how to code",
        workplace: "Google",
        education: "AA",
        postIds: [1,4,6]
      },
      1: {
        id: 2
        owner_id: 2,
        current_city: "New York",
        hometown: "San Diego",
        about: "Animal lover",
        workplace: null,
        education: null,
        postIds: [2]
      }
    },
    posts: {
      1: {
        profile_id: 2,  
        author_id: 3,
        content: "I love Railsbook!",
        commentIds: [1,4,7],
        likeIds: [1,3,5]
      },
      3: {
        profile_id: 1,  
        author_id: 1,
        content: "My first post!",
        commentIds: [1,4,7],
        likeIds: [1,3,5] 
      }
    },
    comments: {
      4: {
        post_id: 2,
        user_id: 4,
        content: "I agree with you"
      },
      7: {
        post_id: 5,
        user_id: 1,
        content: "Great post!"
      }
    },
    likes: {
      2: {
        post_id: 1,
        user_id: 2,
      },
      8: {
        post_id: 5,
        user_id: 3,
      }
    },
    friendships: {
      1: {
        userA_id: 2,
        userB_id: 3
      },
      2: {
        userA_id: 2,
        userB_id: 4
      },
      3: {
        userA_id: 3,
        userB_id: 5
      },
    },
    requests: {
      1: {
        user_id: 2,
        requester_id: 5
      },
      2: {
        userA_id: 1,
        userB_id: 3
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