# Diagram
![image](https://github.com/MichaelLuuTrong/urimg/assets/117414348/87b62c3f-16f7-45d1-a9de-62e6136d30d4)


# Schema

## `users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | varchar    | not null, unique          |
| email       | varchar    | not null, unique          |
| hashed_password       | varchar    | not null, indexed, unique |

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

## `votes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id   | integer   | not null, foreign key    |
| post_id   | integer   | not null, foreign key    |    |
| up_or_down| boolean| not null |
* `user_id` references `users` table
* `post_id` references `posts` table

