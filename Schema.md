# Postgres Database Schema


 ##    Users

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| username|string|not null, indexed, unique|
| email | string|not null, primary key, unique |
|profile_photo_id|integer |foreign_id | 
| password_digest|string|not null|
| session_token| string|not null,, indexed,unique |
| user_info|string|not null|
| country| string|not null|
|created_at|datetime| not null|
|updated_at|datetime| not null| 


* indexed on `username, unique: true`
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`
* `profile_photo_id` references `photos`


## Lessons 

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| title|string|not null, indexed|
| body|string|not null|
| photo_id | integer|not null, foreign_id, indexed|
| author_id| Integer| not null, foreign_id, indexed|
| category_id| integer| not null, foreign_id, indexed|
| published|boolean|not null|
|created_at|datetime| not null|
|updated_at|datetime| not null| 

* indexed on `category_id, unique: true`
* indexed on `photo_id, unique: true`
* indexed on `author_id, unique: true`
* `photo_id` references `photos`
* `author_id` references `users`
* `category_id` references `categories`



## Steps 

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| title|string|not null|
| body |text |not null|
| lesson_id| Integer| not null, foreign_id, indexed|
|created_at|datetime| not null|
|updated_at|datetime| not null| 


* indexed on `lesson_id, unique: true`
* `lesson_id` references `lessons`


## comments

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| body|string|not null|
|comment_type| string| not null|
| parent_id|integer|foreign_id, indexed|
| lesson_id| Integer| not null, foreign_id, indexed|
|author_ id| integer| not null, foreign_id, indexed|
|created_at|datetime| not null|
|updated_at|datetime| not null| 

*comment types are either `question`, `comment`, or `tip`
* indexed on `parent_id, unique: true`
* indexed on `lesson_id, unique: true`
* indexed on `author_id, unique: true`
* `parent_id` references `comments`
* `lesson_id` references `lessons`
* `author_id` references `users`



## Categories
| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| category|string|not null, indexed|
|created_at|datetime| not null|
|updated_at|datetime| not null| 

## Publishes
| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| lesson_id | Integer|not null, foreign key|
| category_id | Integer|not null, foreign key|
| keywords | string_array|not null, foreign key|
* indexed on `lesson_id, 
 indexed on `category_id

* `lesson_id` references `lessons`
* `category_id` references `categories`





| category|string|not null, indexed|
|created_at|datetime| not null|
|updated_at|datetime| not null| 




