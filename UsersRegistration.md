#User Registration

Registering user in the system. 

```
POST    /users/register
```
--
#####Parameters

|    Name   |     Description      |
|-----------|----------------------|
| email     | User's email address |
| password  | User's password      |
| firstName | User's first name    |
| lastName  | User's last name     |

--
#####Response Example (success) 
```javascript
{
  "id": "563e5d3d64cb5c935d44bec4",
  "firstName": "John",
  "lastName": "Doe",
  "email": "demo@account.ok"
}
```

--
#####Response Example (error message) 
```javascript
{
  "message": "User with email demo@account.ok already exists"
}
```