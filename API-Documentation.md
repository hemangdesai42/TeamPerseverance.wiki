# API-Routes

This web app uses the API routes listed below to update the page dynamically so the user can have a smooth, efficient, and fast interaction with the various features of the app.

## User
* A user who is not registered can use the following API route to register as a new user without redirects/refresh.

      * POST       /api/users

* A registered user can use the following API route to login without redirects/refresh.

      * GET        /api/users/:id

## Games
* An authorized user can view all games, select a specific game based on ID, and get all reviews associated with the 
  particular game without redirects/refresh.

      * GET        /api/games
      * GET        /api/games/:id
      * GET        /api/games/:id/reviews

## Ratings
* An authorized user can get all ratings for a specific game, create a new rating for a game, update a rating, and delete 
  a rating for a game without causing any redirects or page refresh with the following api routes respectively:
      
      * GET        /api/games/:id/ratings
      * POST       /api/games/:id/ratings
      * PUT/PATCH  /api/games/:id/ratings/:id
      * DELETE     /api/games/:id/ratings/:id


## Reviews
* An authorized user  when on the page of a game can obtain a single review, create, edit, and or delete a review 
  pertaining to the game page the user is currently on without causing any redirects or page refresh with the following 
  api routes respectively:

      * GET        /api/games/:id/review/:id
      * POST       /api/games/:id/review
      * PUT/PATCH  /api/games/:id/review/:id
      * DELETE     /api/games/:id/review/:id

