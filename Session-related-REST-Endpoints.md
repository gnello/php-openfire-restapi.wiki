- [Retrieve all user session](#retrieve-all-user-session) &mdash; Get all user sessions
- [Retrieve the user sessions](#retrieve-the-user-sessions) &mdash; Get sessions from a user
- [Close all user sessions](#close-all-user-sessions) &mdash; Close/kick sessions from a user.

## Retrieve all user session
Get all user sessions.

#### Method signature
```php
public function retrieveAllUserSession()
```
#### Usage
```php
$result = $api->Sessions()->retrieveAllUserSession();
```

## Retrieve the user sessions
Get sessions from a user.

#### Method signature
```php
public function retrieveUserSessions($username)
```
#### Usage
```php
$result = $api->Sessions()->retrieveUserSessions('angelina');
```

## Close all user sessions
Close/kick sessions from a user.

#### Method signature
```php
public function closeAllUserSessions($username)
```
#### Usage
```php
$result = $api->Sessions()->closeAllUserSessions('brad');
```