- [Retrieve users](#retrieve-users)
- [Retrieve a user](#retrieve-a-user)
- [Create a user](#create-a-user)
- [Delete a user](#delete-a-user)

## Retrieve users
Get all or filtered users.

Method signature
```php
public function retrieveUsers($search = null, $propertyKey = null, $propertyValue = null)
```
You can retrieve all users in this way
```php
$result = $api->Users()->retrieveUsers();
```
or you can retrieve users filtered by **username**, **propertyKey** or **propertyValue** (propertyValue can only be used within propertyKey parameter). **Search** parameter act like the wildcard search %String%, **propertyKey** and  **propertyValue** parameters instead looking exactly the value passed
```php
//retrieve all users who have a username that starts with the letter 'p'
$result = $api->Users()->retrieveUsers('p');

//retrieve all users that contain the string 'pippo'
$result = $api->Users()->retrieveUsers('pippo');

//retrieve all users with property 'age'
$result = $api->Users()->retrieveUsers(null, 'age');

//retrieve all users who are 35 years old
$result = $api->Users()->retrieveUsers(null, 'age', 35);
```

## Retrieve a user
Get information over a specific user

Method signature
```php
public function retrieveUser($username)
```
Usage
```php
$result = $api->Users()->retrieveUser('luca');
```

## Create a user
Create a new user

Method signature
```php
public function createUser($username, $password, $name = null, $email = null, $properties = array())
```
Usage
```php
$properties = array('height' => '169', 'weight' => '40');
$result = $api->Users()->createUser('angelina', '123456', 'Angelina Jolie', 'angelinaj@test.com', $properties);
```

## Delete a user
Delete a user

Method signature
```php
public function deleteUser($username)
```
Usage
```php
$result = $api->Users()->deleteUser('brad');
```