# Postgres Database Schema


 ##    Users

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| username|string|not null, indexed, unique|
| email | string|not null, primary key |
|profile_photo_id|integer |foreign_id | 
| password_digest|string|not null|
| session_token| string|not null,, indexed,unique |
|created_at|datetime| not null|
|updated_at|datetime| not null| 

* indexed on `username, unique: true`


## Lessons 

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| title|string|not null, indexed|
| photo_id | integer|not null, foreign_id|
| author_id| Integer| not null, foreign_id|
|created_at|datetime| not null|
|updated_at|datetime| not null| 

## Steps 

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| title|string|not null, indexed|
| body |text |not null|
| lesson_id| Integer| not null, foreign_id|
|created_at|datetime| not null|
|updated_at|datetime| not null| 

## comments

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| body|string|not null|
| parent_id|integer|foreign_id|
| lesson_id| Integer| not null, foreign_id|
|author_ id| integer| not null, foreign_id|
|created_at|datetime| not null|
|updated_at|datetime| not null| 

## Photos
| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| photo|blob|not null|
|created_at|datetime| not null|
|updated_at|datetime| not null| 


