# Intro

## API

### Configuration

| Method Name                | Description                                        | Parameters        | Associated Route      |
| -------------------------- | -------------------------------------------------- | ----------------- | --------------------- |
| ConfigController@startGame | Changes the specified game's status to "on-going". | <ul><li>$id, game ID</li></ul>      | PUT /game/{id}        |
| UserController@get         | Returns a JSON object of the requested user.       | <ul><li>$user, User</li></ul>       | GET /api/users/{user} |
| UserController@update      | Updates the specified user's location.             | <ul><li>$request, Request</li><li>$user, User</li></ul>| PUT /api/users/{user} |
| UserController@store       | Creates and stores a user.                         | <ul><li>$request, Request</li></ul> | POST /api/users       |

### Game