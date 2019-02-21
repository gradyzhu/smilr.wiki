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
        username: "homieslice",
        email: "homer@gmail.com"
        uploadedPhotos: [1, 2]
        ownedAlbums: [1]
        authoredComments: [1, 3],
        favedPhotos: [1]
      },
      25: {
        id: 25,
        username: "bartman",
        email: "bart@gmail.com"
        uploadedPhotos: [3, 4]
        ownedAlbums: [2]
        authoredComments: [2],
        favedPhotos: [2],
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