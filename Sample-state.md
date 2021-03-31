```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "i like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "i want to eat potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "i eat a lot of fruit",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "watson_dean",
        email: "watson@email.dog"       
      },
      25: {
        id: 25,
        username: "Shane_dean",
        email: "shanethedog@email.dog"
       
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Body cannot be blank"],
  },
  session: { currentUserId: 25 }
}

```