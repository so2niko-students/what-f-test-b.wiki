**Get list of courses** `/api/courses`

_Response body:_ 
```
[
 {
  id: int,
  name: string
 },
 ...
]
```
----------------------------------
**Post a course** `/api/courses`

_Request body:_ 
```
{
 name: string
}
```
_Response body:_
```
{
 name: string
}
```
------------------------------------
**Put a course** `api/courses/[id]`

_Request body:_
```
{
 name: string
}
```
_Response body:_
```
{
 id: int,
 name: string
}
```
------------------------------------------
**Delete a course** `/api/courses/[id]`
