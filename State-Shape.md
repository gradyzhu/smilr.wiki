```
{
  entities: {
    photos: {
      1: {
        id: 1,
        user_id: 32,
        album_id: 3,
        title: "sequoia national park"
        description: "having a great time hiking and enjoying nature"
      },
      2: {
        id: 2,
        user_id: 29,
        album_id: null,
        title: "happy new year!"
        description: "wishing a happy new year to all my friends and family"
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        email: "homersimpson@gmail.com"
        authoredChirpIds: [1, 3],
        likedChirpIds: [1],
        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
        likedChirpIds: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```