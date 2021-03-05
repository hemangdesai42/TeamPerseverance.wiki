# API-Routes

This web app uses the API routes listed below to update the page dynamically so the user can have a smooth, efficient, and fast interaction with the various features of the app.


## Ratings
* An authorized user can get all ratings for a specific game, create a new rating for a game, update a rating, and delete 
  a rating for a game without causing any redirects or page refresh with the following api routes respectively:
      
      * POST       /api/games/:id/ratings
      * PUT/PATCH  /api/games/:id/ratings/:id
      * DELETE     /api/games/:id/ratings/:id


## Reviews
* An authorized user  when on the page of a game can obtain a single review, create, edit, and or delete a review 
  pertaining to the game page the user is currently on without causing any redirects or page refresh with the following 
  api routes respectively:

      * POST       /api/games/:id/review
      * PUT/PATCH  /api/games/:id/review/:id
      * DELETE     /api/games/:id/review/:id

