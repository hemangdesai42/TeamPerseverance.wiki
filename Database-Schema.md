https://dbdiagram.io/d/60417082fcdcb6230b22ac9d

/***
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null      |
| username        | varchar       | not null       |
| email           | email         | not null      |
| password        | varchar       | not null       |
| bio             | string        | not null      |
***/

Table Users {
  id int [pk, increment] // auto-increment
  name varchar
  username varchar
  email email
  password STRING
  bio STRING
}

Table Games {
  id int [pk, increment]
  name varchar
  genre varchar
  description STRING
  release_date data
  platform STRING
  
 }
 
Table Reviews {
  id int [pk, increment]
  review STRING
  userId int 
  gameId int
  
}

ENUM ShelfCategories {
  played 
  playing 
  wishlist
}

Table GamesShelf {
  id int [pk, increment]
  category ShelfCategories
  userId int
  gameId int
}

Table Rating {
  id int [pk, increment]
  like boolean
  gameId int
  userId int
}




Ref: "Users"."id" < "Reviews"."userId"

Ref: "Games"."id" < "Reviews"."gameId"

Ref: "Users"."id" < "GamesShelf"."userId"

Ref: "GamesShelf"."gameId" < "Games"."id"



Ref: "Games"."id" < "Rating"."gameId"

Ref: "Users"."id" < "Rating"."userId"