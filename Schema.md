# Postgres Database Schema


    Users

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| username|string|not null, indexed, unique|
| email | string|not null, primary key |
| password_digest|string|not null|
| session_token| string|not null,, indexed,unique |
|created_at|datetime| not null|
|updated_at|datetime| not null| 


Lessons 

| Column Name     | Data Type |  Details |
| ----------- | ----------- |-------|
| id | Integer|not null, primary key |
| title|string|not null, indexed|
| photo | blob|not null|
| author_id| Integer| not null|
|created_at|datetime| not null|
|updated_at|datetime| not null| 

Steps 


