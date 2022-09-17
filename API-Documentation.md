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
          "1":{
            "id": 1,
            "workspaceId":1,
            "name": "nah-sana",
            "status": "On Track",
            "dueDate": "2022-09-26",
            "description": "Create the best application ever, nah-sana!",
            "icon": "icon url"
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
      "id":1,
      "workspaceId":1,
      "name": "nah-sana",
      "status": "On Track",
      "dueDate": "2022-09-26",
      "description": "Create the best application ever, nah-sana!",
      "icon": "icon url"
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

### Create a Project

Creates and returns a new project
* Require Authentication: true
* Request
  * Method: POST
  * URL: api/projects
  * Headers: 
    * Content-Type: application/json
  * Body: 
  ```json
    {
      "name": "New Project",
      "status": "On Track",
      "dueDate": "2022-09-26",
      "description": "A new project",
      "icon": "Image url"
    }
  ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "workspaceId":1,
      "name": "New Project",
      "status": "On Track",
      "dueDate": "2022-09-26",
      "description": "A new project",
      "icon": "Image url"
    }
    ```
* Error response: Body validation error

  * Status Code: 400

  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "dueDate": "Date is not valid",
        "description": "Description must be less than 500 characters"
      }
    }
    ```

### Edit an existing project
Updates and returns an existing project
* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/projects/:projectId
  * Headers: 
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "name": "nah-sana - UPDATED",
      "status": "On Hold",
      "dueDate": "2022-09-26",
      "description": "Create the best application ever, nah-sana! UPDATED",
      "icon": "icon url"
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
          "workspaceId":1,
          "name": "nah-sana - UPDATED",
          "status": "On Hold",
          "dueDate": "2022-09-26",
          "description": "Create the best application ever, nah-sana! UPDATED",
          "icon": "icon url"
        }
    ```
* Error response: Body validation error

  * Status Code: 400

  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "dueDate": "Date is not valid",
        "description": "Description must be less than 500 characters"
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
         "1": {
                "id": 1,
                "userId": 1,
                "projectId": 1,
                "name": "do this",
                "dueDate": "09/17/2022",
                "description": "Do the thing",
                "complete": false
            },
         "2": {
                "id": 2,
                "userId": 2,
                "projectId": 1,
                "name": "do this",
                "dueDate": "09/17/2022",
                "description": "Do Landuary",
                "complete": false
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
        "1": {
                "id": 1,
                "userId": 1,
                "projectId": 1,
                "name": "do this",
                "dueDate": "09/17/2022",
                "description": "Do the thing",
                "complete": false
            },
        "2": {
                "id": 2,
                "userId": 2,
                "projectId": 1,
                "name": "do this",
                "dueDate": "09/17/2022",
                "description": "Do Landuary",
                "complete": false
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
        "1": {
                "id": 1,
                "userId": 1,
                "projectId": 1,
                "dueDate": "09/17/2022",
                "description": "Do the thing",
                "complete": false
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


### Get details of a task by id

Returns the details of a task by task id
* Request
  * Method: Get
  * URL: api/tasks/:taskId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "id": 1,
        "userId": 1,
        "projectId": 1,
        "name": "task name",
        "dueDate": "09/17/2022",
        "description": "task description",
        "complete": false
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
        "userId": 1,
        "projectId": 1,
        "name": "task name",
        "dueDate": "09/17/2022",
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
         "userId": 1,
         "projectId": 1,
         "name": "task name",
         "dueDate": "09/17/2022",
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
        "userId": 1,
        "name": "task name",
        "dueDate": "09/17/2022",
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
        "userId": 1,
        "projectId": 1,
        "name": "task name",
        "dueDate": "09/17/2022",
        "description": "task description",
        "complete": true
      }
    ```

* Error Response: Couldn't find task with the specified id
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
### Get a User profile
Returns a user profile specified by id
* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/:userId
  * Body: none

* Successful Response: 
  * Status Code: 200
  * Headers: 
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "id": "1",
      "firstName": "Demo",
      "lastName": "User",
      "email": "demouser@aa.io",
      "role": "lead",
      "image": "sample.html",
      "pronouns": "she/her/hers",
      "department": "RD"
    }
    ```
* Error Response: Couldn't find a user with the specified id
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

### Edit a User Profile
Updates and returns a user profile
* Require Authentication: true
* Require Proper Authorization: Profile must belong to the current user
* Request: 
  * Method: PUT
  * URL: /api/users/:userId
  * Headers: 
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "firstName": "Demooo",
      "lastName": "Userrr",
      "email": "demouserrr@aa.io",
      "role": "manager",
      "image": "sample.html",
      "pronouns": "she/her/hers",
      "department": "RD"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers: 
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "id": "1",
      "firstName": "Demooo",
      "lastName": "Userrr",
      "email": "demouserrr@aa.io",
      "role": "manager",
      "image": "sample.html",
      "pronouns": "she/her/hers",
      "department": "RD"
    }
    ```  
* Error Response: Body Validation Errors
  * Status Code: 400
  * Headers: 
    * Content-Type: application/json
    * Body: 
      ```json
      {
        "message": "Validation error",
        "statusCode": 400,
        "errors": {
          "firstName": "First name is required",
          "lastName": "Last name is required",
          "email": "Email is invalid",
          "role": "Role is invalid",
          "image": "Image is invalid",
          "pronouns": "Pronouns are invalid",
          "department": "Department is invalid"
        }
      }
      ```
* Error Response: Couldn't find a user with the specified id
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
                    "workspaceId":1,
                    "name": "Projects",
                    "status": {},
                    "dueDate": {},
                    "description": {},
                    "icon": {}
                    }
                },
            "tasks": {
                "taskId": {
                    "id": 1,
                    "userId": 1,
                    "projectId": 1,
                    "dueDate": "09/17/2022",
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
* Error response: Couldn't find a user with the specified email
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

### Add users to a workspace

Adds any number of users to a workspace when they are invited by another user
* Request
  * Method: POST
  * URL: api/workspaces/:workspaceId/users
  * Body: 
    ```json
      {
        users: [ ...userIds ]
      }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
      {
        "users": [ ...allUserIds ]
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

### Add a user to a project

Adds a user to a project when they are invited by another user
* Request
  * Method: POST
  * URL: api/projects/:projectId/users
  * Body: 
    ```json
      {
        usersId: 1
      }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
      {
        "users": [ ...allUserIds ]
      }
    ```
* Error Response: Couldn't find Project with the specified id
  * Status Code: 404
  * Heasers:
    * Content-Type: application/json
  * Body:

  ```json
    {
        "message": "Project couldn't be found",
        "statusCode": 404
    }
  ```

### Remove a user from a project

Removes a user from a workspace by workspace id and user id
* Request
  * Method: DELETE
  * URL: api/projects/:projectId/users/:userId
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "message": "Successfully removed user from project",
        "statusCode": 201
      }
    ```
* Error Response: Couldn't find Project with the specified id
  * Status Code: 404
  * Heasers:
    * Content-Type: application/json
  * Body:

  ```json
    {
        "message": "Project couldn't be found",
        "statusCode": 404
    }
  ```

* Error Response: Couldn't find User with the specified id on Project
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