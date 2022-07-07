![schema](https://user-images.githubusercontent.com/95829246/177430102-403d8d0e-d451-4bd9-9bda-613b7d3b103e.png)

## `users`
| column name | column type | constraints|
|-------------|-------------|------------|
| id | integer | not null, primary key |
| email | varchar | not null, unique |
| first_name | varchar | not null |
| last_name | varchar | not null |
| username | varchar | not null, unique |
| date_of_birth | date | not null |
| hashed_password | varchar | not null, unique |
| profile_img | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## `tweets`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| content | varchar(280) | not null |
| user_id | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table


## `replies`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| content | varchar(280) | not null |
| user_id | integer | not null |
| tweet_id | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table
* `tweet_id` references `tweets` table


## `followers`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| follower_id | integer | not null |
| followed_id | integer | not null |
* `follower_id` references `users` table
* `followed_id` references `users` table


## `likes for tweets`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| tweet_id | integer | not null |
* `user_id` references `users` table
* `tweet_id` references `tweets` table


## `likes for replies`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| replies_id | integer | not null |
* `user_id` references `users` table
* `replies_id` references `replies` table