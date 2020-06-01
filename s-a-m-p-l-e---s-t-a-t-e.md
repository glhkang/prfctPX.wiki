```
{
 entities: {
    users: {
      1: {
        id: 1,
        username: "annieleibovitz",
        email: "aleibovitz@gmail.com",
        photos: [5, 6],
        follower_ids: [2, 3],
        comment_ids: [13, 15],
        profile_photos: [5, 6]
      },
      2: {
        id: 2,
        username: "andywarhol",
        email: "andywarhol@iCloud.com",
        photos: [7],
        follower_ids: [1, 3],
        comment_ids: [10, 12, 14],
        profile_photos: []
      },
      3: {
        id: 3,
        username: "davidlachapelle",
        email: "davidlachapelle@hotmail.com",
        photos: [8, 9],
        follower_ids: [2],
        comment_ids: [11],
        profile_photos: [8, 9]
      }
    },
    photos: {
      5: {
        id: 5,
        title: "Karl Lagerfeld",
        description: "Portrait of Karl Lagerfeld",
        category: "Portrait",
        location: "Paris",
        photographer_id: 1,
        archived: "False",
        comment_ids: [10]
      },
      6: {
        id: 6,
        title: "John and Yoko",
        description: "The famous Rolling Stone cover...",
        category: "Portrait",
        location: "NYC",
        photographer_id: 1,
        archived: "False",
        comment_ids: [11, 12]
      },
      7: {
        id: 7,
        title: "Self-Portrait",
        description: "A polaroid featuring my face",
        category: "Portrait",
        location: "LA",
        photographer_id: 2,
        archived: "True",
        comment_ids: [13]
      },
      8: {
        id: 8,
        title: "Last Supper",
        description: "From the series Jesus is my Homeboy",
        category: "Contemporary Realism",
        location: "NYC",
        photographer_id: 3,
        archived: "False",
        comment_ids: [14]
      },
      9: {
        id: 9,
        title: "After the Deluge: Statue",
        description: "From the series Museum",
        category: "Contemporary Realism",
        location: "Somewhere in LA",
        photographer_id: 3,
        archived: "False",
        comment_ids: [15]
      }
    },
    comments: {
      10: {
        id: 10,
        photo_id: 5,
        commenter_id: 2
      },
      11: {
        id: 11,
        photo_id: 6,
        commenter_id: 3
      }
      12: {
        id: 12,
        photo_id: 6,
        commenter_id: 2,
        parent_commenter_id: 11
      }
      13: {
        id: 13,
        photo_id: 7,
        commenter_id: 1
      }
      14: {
        id: 14,
        photo_id: 8
        commenter_id: 2
      }
      15: {
        id: 15,
        photo_id: 9
        commenter_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    photoTitle: ["Your submission must have a title"]
  },
  session: { currentUserId: 5 }
}