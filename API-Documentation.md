API-Routes

This web app uses the API routes listed below to update the page dynamically so the user can have a smooth, efficient, and fast interaction with the various features of the app.

Reviews
* A logged in user when on the page of a game can obtain, create, edit, and or delete a review pertaining to the game page the user is currently on without causing any redirects or page refresh with the following api routes respectively:

      * GET        /api/games/:id/review
      * POST       /api/games/:id/review
      * PUT/PATCH  /api/games/:id/review
      * DELETE     /api/games/:id/review

