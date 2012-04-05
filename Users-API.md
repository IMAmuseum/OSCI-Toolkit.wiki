The Users API provides the ability register and log in users.

## Determining a User's session state
(HTTP POST http://example.com/api/users)

* Parameters
    * action (required) - "status"

The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean),
    // if successful 
    user: {
        username: (string),
        email: (string),
        id: (int)
    }
}
```

## Logging in a User 
(HTTP POST http://example.com/api/users)

* Parameters
    * action (required) - "login" 
    * username (required) - The username of the user to be logged in
    * password (required) - The password of the user to be logged in

If successful the response will include the necessary HTTP headers to set an authentication cookie.
The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean),
    error: (string), // if applicable
    // if successful
    user: {
        username: (string),
        email: (string),
        id: (int)
    }
}
```

## Registering a User
(HTTP POST http://example.com/api/users)

* Parameters
    * action (required) - "register"
    * username (required) - The username of the user to be registered
    * password (required) - The password of the user to be registered
    * email (required) - The email address of the user to be registered

The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean),
    // if successful 
    user: {
        username: (string),
        email: (string),
        id: (int)
    }
    error: (string) // if applicable
}
```