```
{
    "session": {
        "currentUser": { /*user info*/},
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
        1: {
            id: "1",
            firstName: "Demo",
            lastName: "User",
            email: "demouser@aa.io",
            role: "lead",
            image: "sample.html",
            pronouns: "she/her/hers",
            department: "RD"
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
    }
}

```