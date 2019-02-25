```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        userId: 11,
        albumId: 1,
        title: "back at Moe's",
        description: "the boy barney and I having a grandiose time"
      },
      2: {
        id: 2,
        userId: 11,
        albumId: null,
        title: "mags-lis-bart",
        description: "these silly kids will never grow up"
      },
      3: {
        id: 3,
        userId: 25,
        albumId: null,
        title: "thrill-house",
        description: "no comment needed"
      },
      4: {
        id: 4,
        userId: 25,
        albumId: null,
        title: "me and my little sister!",
        description: "you're a pain in the butt but i still love ya",
      }

    },

    albums: {
      1: {
        id: 1,
        name: "The Family",
        description: "My beautiful family, Santa's Little Helper, and Snowball",
        ownerId: 11, 
      }
    },

    users: {
      11: {
        id: 11,
        username: "homieslice",
        email: "homer@simp.com"
      },
      25: {
        id: 25,
        username: "bartman",
        email: "bart@simp.com",
     }
    },

    comments: {
      1: {
        id: 1,
        authorId: 11,
        photoId: 1,
        body: "<3"
      },
      2: {
        id: 2,
        authorId: 25,
        photoId: 2,
        body: "aye carumba!"
      },
      3: {
        id: 3,
        authorId: 11,
        photoId: 1,
        body: "wowwww"
      }
    },

    tags: {
      1: {
        id: 1,
        name: "family",
      },
      2: {
        id: 2,
        name: "bff",
      }
    },

    photoTags: {
      3: {
        id: 3, 
        photoId: 1,
        tagId: 10
      },
      82: {
        id: 82, 
        photoId: 3,
	tagId: 12
      }
    },
        
    photoComments: {
      1: {
      	id: 1,
	photoId:,
	commentId: 
      },
      2: {
      	id: 2,
	photoId:,
	commentId: 
      }
    },

    albumPhotos: {
      1: {
      	id: 1,
        photoId: 34,
	albumId: 72,
      },
      2: {
      	id: 2,
        photoId: 21,
	albumId: 15,
      },
    },

    ownerAlbums: {
      23: {
        id: 23
        ownerId: 3
        albumId: 7
      },
      32: {
        id: 32
        ownerId: 4
        albumId: 12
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