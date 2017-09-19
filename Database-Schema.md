## `users`

| column name | data type | details | 
| :---         |     :---:      |  :--- |
| id  |   integer   |  not null, primary key  |
| full_name     |    string  |   not null   |
| username     |    string  |   not null, indexed, unique   |
| user_blurb     |    string  |   not null   |
| email   |   string |  not null, indexed, unique  |
| password_digest     |   string   |  not null    |
| session_token   |  string  | not null, indexed, unique    |
| profile_pic_url     |   string   |  not null    |
| created_at    |   datetime     |    not null   |
| updated_at    |    datetime    |     not null  |

## `posts`

| column name | data type | details | 
| :---         |     :---:      |  :--- |
| id  |   integer   |  not null, primary key  |
| caption     |    text  |   not null   |
| author_id   |   integer |  not null, foreign key  |
| image_url     |   string   |  not null    |
| created_at    |   datetime     |    not null   |
| updated_at    |    datetime    |     not null  |
* author_id references users

## `comments`

| column name | data type | details | 
| :---         |     :---:      |  :--- |
| id  |   integer   | not null, primary key   |
| body     |   string   |   not null   |
| author_id   |  integer  |   not null, indexed, foreign key |
| post_id   |  integer  |   not null, indexed, foreign key |
| created_at    |   datetime     |    not null   |
| updated_at    |    datetime    |     not null  |
* author_id references users
* post_id references posts

## `likes`

| column name | data type | details | 
| :---         |     :---:      |  :--- |
| id  |   integer   | not null, primary key   |
| liker_id     |   integer   |   not null, unique, foreign key  |
| post_id   |  integer  |   not null, unique, foreign key |
| created_at    |   datetime     |    not null   |
| updated_at    |    datetime    |     not null  |
* liker_id references users
* post_id references posts

## `follows`

| column name | data type | details | 
| :---         |     :---:      |  :--- |
| id  |   integer   | not null, primary key   |
| follower_id     |   integer   |   not null   |
| followee_id   |  integer  |   not null |
| created_at    |   datetime     |    not null   |
| updated_at    |    datetime    |     not null  |
* follower_id and followee_id both reference users
