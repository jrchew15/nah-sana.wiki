```
{
    "session": {
         "currentUser": {
            "id": 1,
            "firstName": "John",
            "lastName": "Doe",
            "role": "role_name",
            "email": "jdoe@gmail.com",
            "image": "image_url.jpg",
            "pronouns": "they/them/their",
            "department": "department_name",
            "Workspaces": {
                "id": {
                    "id": 1,
                    "name": "workspace_name"
                }
            }
        }
    },
    "workspace": {
        "id": 1,
        "name": "workspace_name",
    },
    "projects": {
        "id":{
            "workspace_id":1,
            "name": "project_name",
            "status": "On Track",
            "due_date": "09/17/2022,
            "description": "project_description",
            "icon": "icon_img.jpg"
        }
    },
    "users": {
        /*this workspace's users info*/
    },
    "tasks": {
        "task_id": {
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