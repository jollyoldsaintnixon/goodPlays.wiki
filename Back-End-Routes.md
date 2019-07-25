# API End Points
## Users
* GET /api/users - returns user profile information, as well as the user's game racks, circles, and comments
* POST /api/users - sign up new user
## Session
* POST /api/session - log in
* DELETE /api/session - log out
## Games
* GET /api/games - returns games index
* GET /api/games/:id - returns target game, including comments
* POST /api/games/:id - adds game to game rack
* DELETE /api/games/:id - removes game from game rack
## Developers
* GET /api/developers - returns developers index
* GET /api/developers/:id - returns target developer, including comments
## Circles
* GET /api/circles - returns circles index
* GET /api/circles/:id - returns target circle
* POST /api/circles/:id - join target circle
* DELETE /api/circles/:id - leave target circle