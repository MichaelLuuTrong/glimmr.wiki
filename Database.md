# Diagram
![image](https://github.com/MichaelLuuTrong/urimg/assets/117414348/87b62c3f-16f7-45d1-a9de-62e6136d30d4)


# Schema

## `users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| email       | string    | not null, unique          |
| hashed_password       | varchar    | not null, indexed, unique |

## `posts`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| poster_id   | integer   | not null, foreign key    |
| title    | string    | not null       |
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