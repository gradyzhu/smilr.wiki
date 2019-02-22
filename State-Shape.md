```
{
  entities: {
    photos: {
      1: {
        id: 1,
        user_id: 11,
        album_id: 1,
        title: "back at Moe's",
        description: "the boy barney and I having a grandiose time"
      },
      2: {
        id: 2,
        user_id: 11,
        album_id: null,
        title: "mags-lis-bart",
        description: "these silly kids will never grow up"
      },
      3: {
        id: 3,
        user_id: 25,
        album_id: null,
        title: "thrill-house",
        description: "no comment needed"
      },
      4: {
        id: 4,
        user_id: 25,
        album_id: null,
        title: "me and my little sister!",
        description: "you're a pain in the butt but i still love ya",
      }

    },
    albums: {
      1: {
        id: 1,
        name: "The Family",
        description: "My beautiful family, Santa's Little Helper, and Snowball",
        owner_id: 11, 
        housedPhotoIds: [1]
      }
    },
    users: {
      11: {
        id: 11,
        username: "homieslice",
        email: "homer@simp.com",
        uploadedPhotos: [1, 2],
        ownedAlbums: [1],
        authoredComments: [1, 3],
        favedPhotos: [1]
      },
      25: {
        id: 25,
        username: "bartman",
        email: "bart@simp.com",
        uploadedPhotos: [3, 4],
        ownedAlbums: [],
        authoredComments: [2],
        favedPhotos: [2],
     }
    },
    comments: {
      1: {
        id: 1,
        author_id: 11,
        photo_id: 1,
        body: "<3"
      },
      2: {
        id: 2,
        author_id: 25,
        photo_id: 2,
        body: "aye carumba!"
      },
      3: {
        id: 3,
        photo_id: 1,
        author_id: 11,
        body: "wowwww"
      }
    },
    tags: {
      1: {
        id: 1,
        name: family,
        taggedPhotosIds: []
      },
      2: {
        id: 2,
        name: bff,
        taggedPhotoIds: []
      }
    },
    photoFaves: {
      1: {
        id: 1,
        faver_id: 11,
        photo_id: 1
      },
      2: {
        id: 2,
        faver_id: 25,
        photo_id: 2
      },
      3: {
        id: 3,
        faver_id: 25,
        photo_id: 1
      }
    }
    photoComments: {
      1: {
      	id: 1,
	photo_id:,
	author_id:,
	comment_id: 
      },
      2: {
      	id: 2,
	photo_id:,
        author_id:,
	comment_id: 
      }
    }
    albumPhotos: {
      1: {
      	id: 1,
        photo_id:,
	album_id:,
	owner_id: 
      },
      2: {
      	id: 2,
        photo_id:,
	album_id:,
	owner_id: 
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 11 }
}
```