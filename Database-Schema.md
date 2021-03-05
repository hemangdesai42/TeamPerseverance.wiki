https://dbdiagram.io/d/60417082fcdcb6230b22ac9d

# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null      |
| username        | varchar       | not null, unique       |
| email           | email         | not null, unique      |
| password        | varchar       | not null       |
| bio             | string        | not null      |

# Games
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null      |
| genre           | varchar       | not null, unique       |
| description     | string        | not null, unique      |
| release_date    | date          | not null       |
| platform        | string        | not null      |



# Reviews
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| review          | STRING       | not null      |
| userId          | int       | not null       |
| gameId          | int        | not null      |



# GamesShelf
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| category        | varchar       | not null      |
| userId          | integer       | not null, unique       |
| gameId          | integer       | not null, unique      |


# Rating
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| rating          | integer       | not null      |
| gameId          | integer       | not null, unique       |
| userId          | integer       | not null, unique      |



Ref: "Users"."id" < "Reviews"."userId"

Ref: "Games"."id" < "Reviews"."gameId"

Ref: "Users"."id" < "GamesShelf"."userId"

Ref: "GamesShelf"."gameId" < "Games"."id"



Ref: "Games"."id" < "Rating"."gameId"

Ref: "Users"."id" < "Rating"."userId"