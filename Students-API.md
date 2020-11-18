> **GET list of all students   `/api/students`**  for Admin, Secretary, Mentor

_Response body:_
[
 {
    "id": int,
    "firstName": "string",
    "lastName": "string"
},  ...
]
***

> **GET one student  `/api/students/id`** for Admin, Secretary, Mentor, Student

_Response body:_
 {
    "firstName": "string",
    "lastName": "string",
     "email": "string",
     "studentGropupId": [int, int...]
}
***

> **POST a student  `/api/student/id`** for Admin and Mentor

_Request body:_
 {
    "id": int,
    "firstName": "string",
    "lastName": "string",
     "email": "string"
}
***

> **PUT a student  `/api/student/id`** for Admin and Secretery

_Request body:_
 {
    "id": int,
    "firstName": "string",
    "lastName": "string",
     "email": "string"
}
***
> **Delete a student  `/api/student/id`** for Admin and Secretary

_Request body:_
 {
    "id": int,
    "firstName": "string",
    "lastName": "string",
     "email": "string"
}
***