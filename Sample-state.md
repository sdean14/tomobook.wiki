```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "im the fluffiest bunny",
        authorId: 11,
        imgUrl: "https://i.pinimg.com/originals/bc/f9/bc/bcf9bcd17c1acf89f12eb18a97c58200.jpg"
      },
      2: {
        id: 2,
        body: "i want to eat yakiniku",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "i eat a lot of fruit",
        authorId: 11,
        imgUrl: "https://lh3.googleusercontent.com/proxy/- 01egRcnQxVv_tRP6YyzmX8gi1cKJ0O40pYREkjnr4VY8gErC7Ekz6zvp9q5klEwozoOBncwsy42HR1a8HzlG0Yd_jI9Ls07w"
      }
    },
    comments: {
      1: {
        id: 1,
        body: "so fluffy!!",
        postId: 1,
        commenterId: 2,
      },
      2: {
        id: 2,
       body: "im so hungry!!",
        postId: 2,
        commenterId: 1,
      },
    },
    users: {
      11: {
        id: 11,
        username: "watson_dean",
        email: "watson@email.dog",
        birthday: 7/17/2012
      },
      25: {
        id: 25,
        username: "Shane_dean",
        email: "shanethedog@email.dog",
        birthday: 4/5/2010
       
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