## API Documentation

## Get all tasks 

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
            "taskId": {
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