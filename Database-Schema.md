https://dbdiagram.io/d/60417082fcdcb6230b22ac9d
---------------------------------------------
column name	data type	details      |
id	integer	not null, primary key
username	string	not null,
email	string	not null, indexed, unique
created_at	datetime	not null
updated-at	datetime	not null