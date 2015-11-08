Authenticates user in the system with help of Basic Access Authentication mechanism. 

```
POST    /users/login
```

In our case email should be used as username.
For more information please refer [wikipedia](https://en.wikipedia.org/wiki/Basic_access_authentication#Client_side)

--
In case of success response will have user details and standard 
response fields. 

In case of fail there will be specific code and localised message.

--
#####Response Example (success) 
```javascript
{
  "id": "56391bb264cbf7b8a1a5cbd3",
  "firstName": "John",
  "lastName": "Doe",
  "email": "demo@account.ok"
}
```

--
#####Response Example (error message) 
```javascript
{
  "message": "Not Authorized"
}
```