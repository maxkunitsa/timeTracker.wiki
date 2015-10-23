Authorises user within the system. 

```
POST    /users/login
```
--
#####Parameters: 

|    Name   |     Description      |
|-----------|----------------------|
| email     | User's email address |
| password  | User's password      |

--
In case of success response will have user details and standard 
response fields. 

In case of fail there will be specific code and localised message.
#####Response (example): 
```javascript
{
    code: 0,
    message: 'Authentication successful',
    data: {
        id: '507f1f77bcf86cd799439011',
        email: 'john@doe.name',
        firstName: 'John',
        lastName: 'Doe'
    }
}
```