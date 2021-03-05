# User-Facing Routes

## /login

Log-in Page

This page displays a log-in form:

     * GET   /login
     
     * POST  /login

## /signup

Sign-Up Page

This page displays a registration form:

     * GET   /signup
    
     * POST  /signup

## /
This page displays the list of games available, a navbar with login, signup, and demo user.

     * GET   /
 
## /home/users/:id

Home Page

This page is where a user lands after logging in or signing up which consists of the users gameshelf, a navbar with a logout option, and a list of games available.

     * GET   /home/users/:id

## /games/:id

Game Page

This page is where the specific game is displayed which includes the reviews and ratings below the game information:

     * GET        /games/:id
     * POST       /games/:id/reviews
     * PUT/PATCH  /games/:id/reviews/:id
     * DELETE     /games/:id/reviews/:id
     * POST       /games/:id/ratings
     * PUT/PATCH  /games/:id/ratings/:id
     * DELETE     /games/:id/ratings/:id

