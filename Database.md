# Diagram
![image](https://github.com/MichaelLuuTrong/glimmr/assets/117414348/29a2c7b6-0f0e-43fe-905a-d7e0a025cbcf)


# Schema

## `users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | varchar    | not null, unique          |
| email       | varchar    | not null, unique          |
| hashed_password | varchar | not null, unique |
| first_name | varchar | not null |
| last_name | varchar | not null |
| profile_photo | image | not null |
| cover_photo | image | not null |

## `posts`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| poster_id   | integer   | not null, foreign key    |
| title    | varchar   | not null       |
| created_at    | timestamp    | not null |
| updated_at    | timestamp    | not null |
* `poster_id` references `users` table

## `images`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| post_id   | integer   | not null, foreign key    |
| image   | image    | not null       |
| caption    | varchar   |  |
* `post_id` references `posts` table

## `comments`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| post_id   | integer   | not null, foreign key    |
| comment   | varchar    | not null       |
| created_at| timestamp | not null |
| updated_at| timestamp | not null |
* `user_id` references `users` table
* `post_id` references `posts` table

## `favorites`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| post_id   | integer   | not null, foreign key    |    |
| created_at| timestamp | not null |
* `user_id` references `users` table
* `post_id` references `posts` table

## `likes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| post_id   | integer   | not null, foreign key    |    |
* `user_id` references `users` table
* `post_id` references `posts` table

