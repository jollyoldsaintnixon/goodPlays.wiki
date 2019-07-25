<pre>
{
  entities: {
    users: {
      1: {
        id: 1,
        username: user1,
        game_rackIds: 1, 2, 3,
        authoredGameReviewIds: 1, 2, 3,
        authoredDeveloperReviewIds: 1, 2, 3,
        circleIds: 1,
      },
      2: {
        id: 2,
        username: dunkey,
        game_racks: 4, 5, 6,
        authoredGameReviews: 4, 5, 6,
        authoredDeveloperReviews: 4, 5, 6,
        circles: 1,
      },
      3: {
        id: 3,
        username: user3,
        game_racks: null,
        authoredGameReviews: null,
        authoredDeveloperReviews: null,
        circles: null,
      },
    },
    games: {
      101: {
        id: 101,
        title: Into The Breach,
        genres: Turn-Based Strategy, Single Player, Sci-Fi,
        summary: "Humans from post-apocalypse reality return to 
        present day to try to prevent the ..." ,
        releaseDate: 2018,
        platform: Windows, macOS, Nintendo Switch,
        developerId: 101,
        reviewIds: 5, 6, 7,
        gameRackIds: 7, 8, 9,
      },
      25: {
        id: 25,
        title: Super Mario Bros. 2,
        genre: Platformer,
        summary: "Mario returns with rage and radishes to ...",
        releaseDate: 1988,
        platform: NES, SNES, GBA,
        developerId: 202,
        reviewIds: 101, 102, 105,
        gameRackIds: 7, 9, 11,
      },
    },
    Developers: {
      101: {
        id: 101,
        name: Subset Games,
        summary: "...",
        gameIds: 101,
      },
   },
   GameRacks: {
    8: {
      id: 8,
      userId: 56,
      gameIds: 72, 345, 9,
      },
    9: {
      id: 9,
      userId: 57,
      gameIds: 73, 346, 10,
      },
   },
   GameReviews: {
      9: {
         id: 9,
         title: "so 1337",
         body: "so sweet",
         gameId: 101,
         authorId: 1,
      },
      10: {
         id: 10,
         title: "**Supa** Mario Brothers Two!",
         body: "..(dunkey speak)..",
         gameId: 25,
         authorId: 2,
      },
   },
   DeveloperReviews: {
      1: {
         title: "Not enough loot boxes",
         body: "title says it all",
         developerId: 25,
         authorId: 2,
      },
   },
   
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username or password"],
    signUp: ["Invalid Password- must be at least 8 characters"],
    signUp: ["Username already taken"],
    reviewForm: ["Review title cannot be blank"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 2 },
}
</pre>