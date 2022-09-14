# API Documentation

## Projects
### Get all projects on a workspace

Returns all the projects by workspace id
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/workspaces/:workspaceId/projects
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "projects": {
          "id":{
            "id": 1,
            "workspace_id":1,
            "name": "Projects",
            "status": {},
            "due_date": {},
            "description": {},
            "icon": {}
          }
        }
    }
    ```

### Get details of a project from an id

Returns the details of a project specified by its id
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/projects/:projectId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "projects": {
         "id":{
            "workspace_id":1,
            "name": "Projects",
            "status": {},
            "due_date": {},
            "description": {},
            "icon": {}
        }
        }
    }
    ```
* Error response: Couldn't find a Spot with the specified id

* Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Spot couldn't be found",
  "statusCode": 404
}
```

### Create a Project

Creates and returns a new project
* Require Authentication: true
* Request
  * Method: POST
  * URL: api/projects
  * Body: 
  ```json
            "name": "Projects",
            "status": null,
            "due_date": {},
            "description": {},
            "icon": {}
  ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
         "1":{
            "id": 1,
            "workspace_id":1,
            "name": "Projects",
            "status": {},
            "due_date": {},
            "description": {},
            "icon": {}
        }
    }
    ```
* Error response: Couldn't find a Spot with the specified id

* Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Spot couldn't be found",
  "statusCode": 404
}
```
### Deletes an existing project
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: api/projects/:projectId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```
* Error response: Couldn't find a Project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Project couldn't be found",
      "statusCode": 404
    }
    ```



## Tasks

### Get all tasks of current user

Returns all the tasks
* Request
  * Method: GET
  * URL: api/tasks
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "tasks": {
            "1": {
                "id": 1,
                "user_id": 1,
                "project_id": 1,
                "name": "do this",
                "due_date": "09/17/2022",
                "description": "Do the thing",
                "complete": false
            },
            "2": {
                "id": 2,
                "user_id": 2,
                "project_id": 1,
                "name": "do this",
                "due_date": "09/17/2022",
                "description": "Do Landuary",
                "complete": false
            }
        }
    }
    ```


### Get all tasks by a Project's id

Returns all the tasks that belong to a project specified by id.

* Request
  * Method: GET
  * URL: /api/projects/:projectId/tasks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "tasks": {
        "1": {
                "id": 1,
                "user_id": 1,
                "project_id": 1,
                "name": "do this",
                "due_date": "09/17/2022",
                "description": "Do the thing",
                "complete": false
            },
        "2": {
                "id": 2,
                "user_id": 2,
                "project_id": 1,
                "name": "do this",
                "due_date": "09/17/2022",
                "description": "Do Landuary",
                "complete": false
            }
      }
    }
    ```

* Error response: Couldn't find a Project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Project couldn't be found",
      "statusCode": 404
    }
    ```

### Get all tasks by a user's id who is in the same workspace as current user

Returns all the tasks that belong to a user specified by id.

* Request
  * Method: GET
  * URL: /api/users/:userId/tasks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "tasks": {
        "1": {
                "id": 1,
                "user_id": 1,
                "project_id": 1,
                "due_date": "09/17/2022",
                "description": "Do the thing",
                "complete": false
            }
      }
    }
    ```

* Error response: Couldn't find a user with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```


### Create a task

Creates and returns a new task on a project by project id, optionally assigned to a user
* Request
  * Method: POST
  * URL: api/projects/:projectId/tasks
  * Body:

  ```json
    {
        "user_id": 1,
        "name": "task name",
        "due_date": "09/17/2022",
        "description": "task description"
    }
  ```
* Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
                "id": 1,
                "user_id": 1,
                "project_id": 1,
                "name": "task name",
                "due_date": "09/17/2022",
                "description": "task description",
                "complete": false
      }
    ```

### Update a task

Updates information of a task by task id
* Request
  * Method: PUT
  * URL: api/tasks/:taskId
  * Body:

  ```json
    {
        "user_id": 1,
        "name": "task name",
        "due_date": "09/17/2022",
        "description": "task description",
        "complete": true
    }
  ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
                "id": 1,
                "user_id": 1,
                "project_id": 1,
                "name": "task name",
                "due_date": "09/17/2022",
                "description": "task description",
                "complete": true
      }
    ```

* Error Response: Couldn't find task with the specified id
  * Status Code: 404
  * Heasers:
    * Content-Type: application/json
  * Body:

  ```json
    {
        "message": "Task couldn't be found",
        "statusCode": 404
    }
  ```

### Delete a Task

Delete an existing task.

* Request
  * Method: DELETE
  * URL: /api/tasks/:taskId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```
* Error response: Couldn't find a task with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Task couldn't be found",
      "statusCode": 404
    }
    ```


## Profile for each user


## Workspace
### Get Workspace info
Returns all the projects by workspace id
* Require Authentication: true
* Request
  * Method: GET
  * URL: api/workspaces/:workspaceId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Workspace":{
            "workspace": {
                "id": 1,
                "name": "workspace_name",
                },
            "projects": {
                "id":{
                    "id": 1,
                    "workspace_id":1,
                    "name": "Projects",
                    "status": {},
                    "due_date": {},
                    "description": {},
                    "icon": {}
                    }
                },
            "tasks": {
                "taskId": {
                    "id": 1,
                    "user_id": 1,
                    "project_id": 1,
                    "due_date": "09/17/2022",
                    "description": "Do the thing",
                    "complete": false
                    }
                },
            "users": {
                "1": {
                    "id": "1",
                    "firstName": "Demo",
                    "lastName": "User",
                    "email": "demouser@aa.io",
                    "role": "lead",
                    "image": "sample.html",
                    "pronouns": "she/her/hers",
                    "department": "RD"
                    }
                },
        }
    }
    ```
### Add a User to a Workspace
* Request
  * Method: POST
  * URL: api/workspaces/:workspaceId
  * Body:

  ```json
    {
      "email": "invited_use1@aa.io"
    }
  ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully send invitation email",
      "statusCode": 200
    }
    ```
* Error response: Couldn't find a user with the specified meail
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Remove a user from a workspace

Removes a user from a workspace by workspace id and user id
* Request
  * Method: DELETE
  * URL: api/workspaces/:workspaceId/users/:userId
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "message": "Successfully removed user from workspace",
        "statusCode": 201
      }
    ```
* Error Response: Couldn't find Workspace with the specified id
  * Status Code: 404
  * Heasers:
    * Content-Type: application/json
  * Body:

  ```json
    {
        "message": "Workspace couldn't be found",
        "statusCode": 404
    }
  ```

* Error Response: Couldn't find User with the specified id on Workspace
  * Status Code: 404
  * Heasers:
    * Content-Type: application/json
  * Body:

  ```json
    {
        "message": "User couldn't be found",
        "statusCode": 404
    }
  ```