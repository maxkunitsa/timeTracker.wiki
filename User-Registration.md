Registering user in the system. 

```
POST    /users/register
```

Parameters should be sent: 

|    Name   |     Description      |
|-----------|----------------------|
| email     | User's email address |
| password  | User's password      |
| firstName | User's first name    |
| lastName  | User's last name     |

Example: 
```javascript
{
    email: 'demo@my.domain',
    password: 'demo',
    firstName: 'John',
    lastName: 'Doe'
}
```