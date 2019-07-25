Component Tree Structure:

*  Root
  * App
    * NavBar
    * (main components)
    * Footer

Main Component Routes:

* /; /signout
  * Splash Page
* /login; /signup
  * SessionForm
* /games
  * GameIndex
* /games/:gameId
  * GameShowPage
    *GameCommentIndex
* /developers
  * DeveloperIndex
* /developers/:developerId
  * DeveloperShowPage
    * DeveloperCommentIndex
* /users/:userId
  * ProfileComponent
  * GameRackIndex
    *GameRackGames
  * JoinedCircles
    * CircleFriendsProfileIndex
  * CommentIndex
* /circles
  * CircleIndex
* /circles/:circleId
  * CircleShowPage

