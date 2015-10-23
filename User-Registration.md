Registering user in the system. 

```
POST    /users/register
```
--
#####Parameters: 

|    Name   |     Description      |
|-----------|----------------------|
| email     | User's email address |
| password  | User's password      |
| firstName | User's first name    |
| lastName  | User's last name     |

--
#####Response (example): 
```javascript
{
    code: 0,
    message: 'Registration successful',
    data: {
        id: '507f1f77bcf86cd799439011',
        email: 'john@doe.name',
        firstName: 'John',
        lastName: 'Doe'
    }
}
```