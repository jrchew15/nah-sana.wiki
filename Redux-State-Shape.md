```
{
    "session": {
         "currentUser": {
            "id": "integer",
            "firstName": "string",
            "lastName": "string",
            "role": "string",
            "email": "string",
            "image": "string",
            "pronouns": "string",
            "department": "string",
            "Workspaces": {
                "id": {
                    "id": "integer",
                    "name": "string"
                }
            }
        }
    },
    "workspace": {
        /*current workspace info*/
    },
    "projects": {
        "id":{
            "workspace_id":{},
            "name": {},
            "status": {},
            "due_date": {},
            "description": {},
            "icon": {}
        }
    },
    "users": {
        /*this workspace's users info*/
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
    }
}

```