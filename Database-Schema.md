# Welcome to the Todolist Database Schema:
![image](https://user-images.githubusercontent.com/91270578/158275421-9c01f747-4be4-479e-bcdb-e008fbfa0c1f.png)


## Users

| Column Name     | Data Type | Details                         |
| --------------- | --------- | ------------------------------- |        
| id              | integer   | not null, pk                    |
| email           | string    | maxLength: 50, not null         |
| username        | string    | maxLength: 20, not null, unique |
| hashed_password | string    | maxLength: 30, not null         |

## Projects

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| user_id     | integer   | not null, fk |
| title       | text      | not null     |
| description | text      | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `user_id` references `users` table

## Tasks

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| project_id  | integer   | not null, fk |
| title       | text      | not null     |
| description | text      | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `project_id` references `projects` table

## Sections

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| project_id  | integer   | not null, fk |
| section     | text      | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `project_id` references `projects` table

## Notes

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| project_id  | integer   | not null, fk |
| note        | text      | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `project_id` references `projects` table