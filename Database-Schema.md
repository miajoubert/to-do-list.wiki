# Welcome to the Todolist Database Schema:
![image](https://user-images.githubusercontent.com/91270578/158275421-9c01f747-4be4-479e-bcdb-e008fbfa0c1f.png)


Table users {
  id int [pk, increment]
  email varchar[50]
  username varchar[20]
  hashed_password varchar
  created_at timestamp
}

Table projects {
  id int [pk, increment]
  user_id [fk]
  title varchar
  created_at timestamp
  updated_at timestamp
}
Ref: projects.user_id > users.id 

Table tasks {
  id int [pk, increment]
  project_id [fk]
  task varchar
  description varchar
  created_at timestamp
  updated_at timestamp
}
Ref: tasks.project_id > projects.id 

Table sections {
  id int [pk, increment]
  project_id [fk]
  section varchar
  created_at timestamp
  updated_at timestamp
}
Ref: sections.project_id > projects.id 

Table notes {
  id int [pk, increment]
  project_id [fk]
  note varchar
  created_at timestamp
  updated_at timestamp
}
Ref: notes.project_id > projects.id 