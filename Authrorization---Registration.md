#### `/api/accounts/auth` 
##### Request Headers: 
`Content-Type: application/json`
##### --> 
##### Request Body: 
```
{
  email: string
  password: string
}
```
##### <-- 
##### Response headers: 
`Authorization: Bearer *JWT*`

##### Response Body:
```
{
    "firstName": string,
    "lastName": string,
    "role": int,
    "id": int
}
```

#### `/api/accounts/reg` 

##### Request Headers: 
`Content-Type: application/json`

##### --> 
##### Request Body: 
```
{
 email: string
 firstName: "string
 lastName: "string
 password: string
 confirmPassword: string
}
```
##### <-- 
##### Response Body:
```
{
 id: int
 firstName: string
 lastName: string
 email: string
 role: int
 isActive: boolean
}
```