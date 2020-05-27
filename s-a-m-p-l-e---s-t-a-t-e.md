```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "annieleibovitz",
        email: "aleibovitz@gmail.com",
        photos: [5, 6],
        follower_ids: [2, 3],
      },
      2: {
        id: 2,
        username: "andywarhol",
        email: "andywarhol@iCloud.com",
        photos: [7],
        follower_ids: [1, 3],
      },
      3: {
        id: 3,
        username: "davidlachapelle",
          email: "davidlachapelle@hotmail.com",
        photos: [8, 9],
        follower_ids: [2],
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
        archived: "No"
      },
      6: {
        id: 6,
        title: "John and Yoko",
        description: "The famous Rolling Stone cover...",
        category: "Portrait",
        location: "NYC",
        photographer_id: 1,
        archived: "No"
      },
      7: {
        id: 7,
        title: "Self-Portrait",
        description: "A polaroid featuring my face",
        category: "Portrait",
        location: "LA",
        photographer_id: 2,
        archived: "Yes"
      },
      8: {
        id: 8,
        title: "Last Supper",
        description: "From the series Jesus is my Homeboy",
        category: "Contemporary Realism",
        location: "NYC",
        photographer_id: 3,
        archived: "No"
      },
      9: {
        id: 9,
        title: "After the Deluge: Statue",
        description: "From the series Museum",
        category: "Contemporary Realism",
        location: "Somewhere in LA",
        photographer_id: 3,
        archived: "No"
      }
    },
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