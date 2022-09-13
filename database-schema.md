table Users {
  id integer [pk]
  firstName string
  lastName string
  role string
  email string
  image string [null]
  pronouns string
  department string
}

table Projects {
  id integer [pk]
  workspace_id integer [ref: > Workspaces.id]
  name string
  status string
  due_date date
  description string
  icon string
}

table Tasks {
  id integer [pk]
  user_id integer [ref: > Users.id]
  project_id integer [ref: > Projects.id]
  due_date date
  description string
  complete boolean
}

table Workspaces {
  id integer [pk]
  name string [not null]
}

table user_projects {
  id integer [pk]
  user_id integer [ref: > Users.id]
  project_id integer [ref: > Projects.id]
}

table user_workspaces {
  id integer [pk]
  workspace_id integer [ref: > Workspaces.id]
  user_id integer [ref: > Users.id]
}

