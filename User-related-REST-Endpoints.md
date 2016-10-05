- [Retrieve users](#retrieve-users) &mdash; Get all or filtered users
- [Retrieve a user](#retrieve-a-user) &mdash; Get information over a specific user
- [Create a user](#create-a-user) &mdash; Create a new user
- [Delete a user](#delete-a-user) &mdash; Delete a user
- [Update a user](#update-a-user) &mdash; Update/rename a user
- [Retrieve all user groups](#retrieve-all-user-groups) &mdash; Get group names of a specific user
- [Add user to groups](#add-user-to-groups) &mdash; Add user to groups
- [Add user to group](#add-user-to-group) &mdash; Add user to group
- [Delete a user from a groups](#delete-a-user-from-a-groups) &mdash; Remove a user from a groups
- [Delete a user from a group](#delete-a-user-from-a-group) &mdash; Remove a user from a group
- [Lockout a user](#lockout-a-user) &mdash; Lockout/ban the user from the chat server
- [Unlock a user](#unlock-a-user) &mdash; Unlock/unban the user
- [Retrieve user roster](#retrieve-user-roster) &mdash; Get roster entries from a specific user
- [Create a user roster entry](#create-a-user-roster-entry) &mdash; Add a new roster entry to a user
- [Delete a user roster entry](#delete-a-user-roster-entry) &mdash; Remove a roster entry from a user
- [Update a user roster entry](#update-a-user-roster-entry) &mdash; Update a roster entry

## Retrieve users
Get all or filtered users.

#### Method signature
```php
public function retrieveUsers($search = null, $propertyKey = null, $propertyValue = null)
```
#### Usage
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
Get information over a specific user.

#### Method signature
```php
public function retrieveUser($username)
```
#### Usage
```php
$result = $api->Users()->retrieveUser('angelina');
```

## Create a user
Create a new user.

#### Method signature
```php
public function createUser($username, $password, $name = null, $email = null, $properties = array())
```
#### Usage
```php
$properties = array('height' => '169', 'weight' => '40', 'married' => 'yes');
$result = $api->Users()->createUser('angelina', '123456', 'Angelina Jolie', 'angelinaj@test.com', $properties);
```

## Delete a user
Delete a user.

#### Method signature
```php
public function deleteUser($username)
```
#### Usage
```php
$result = $api->Users()->deleteUser('brad');
```

## Update a User
Update/rename a user.

#### Method signature
```php
public function updateUser($currentUsername, $username, $password, $name = null, $email = null, $properties = array())
```
#### Usage
```php
$properties = array('married' => 'no');
$result = $api->Users()->updateUser('angelina', 'angelina', '123456', null, null, $properties);
```

## Retrieve all user groups
Get group names of a specific user.

#### Method signature
```php
public function retrieveAllUserGroups($username)
```
#### Usage
```php
$result = $api->Users()->retrieveAllUserGroups('angelina');
```

## Add user to groups
Add user to a groups.

#### Method signature
```php
public function addUserToGroups($username, $groupname)
```
#### Usage
```php
$groups = array('women', 'celebrity');
$result = $api->Users()->addUserToGroups('angelina', $groups);
```

## Add user to group
Add user to a group.

#### Method signature
```php
public function addUserToGroup($username, $groupName)
```
#### Usage
```php
$result = $api->Users()->addUserToGroups('angelina', 'divorced');
```

## Delete a user from a groups
Remove a user from a groups.

#### Method signature
```php
public function deleteUserFromGroups($username, $groupname)
```
#### Usage
```php
$groups = array('married', 'smokers');
$result = $api->Users()->deleteUserFromGroups('angelina', groups);
```

## Delete a user from a group
Remove a user from a group.

#### Method signature
```php
public function deleteUserFromGroup($username, $groupName)
```
#### Usage
```php
$result = $api->Users()->deleteUserFromGroup('angelina', 'young');
```

## Lockout a user
Lockout/ban the user from the chat server. The user will be kicked if the user is online.

Method signature
```php
public function lockoutUser($username)
```
#### Usage
```php
$result = $api->Users()->lockoutUser('brad');
```

## Unlock a user
Unlock / unban the user.

#### Method signature
```php
public function unlockUser($username)
```
#### Usage
```php
$result = $api->Users()->unlockUser('brad');
```

## Retrieve user roster
Get roster entries (buddies) from a specific user.

#### Method signature
```php
public function retrieveUserRoster($username)
```
#### Usage
```php
$result = $api->Users()->retrieveUserRoster('angelina');
```

## Create a user roster entry
Add a new roster entry to a user.

#### Method signature
```php
public function createUserRosterEntry($username, $jid, $nickname = null, $subscriptionType = SubscriptionType::BOTH, $groups)
```
#### Usage
```php
$result = $api->Users()->createUserRosterEntry('brad', 'george', 'George Clooney', SubscriptionType::BOTH, array('friends'));
```

## Delete a user roster entry
Remove a roster entry from a user.

#### Method signature
```php
public function deleteUserRosterEntry($username, $jid)
```
#### Usage
```php
$result = $api->Users()->deleteUserRosterEntry('angelina', 'george');
```

## Update a user roster entry
Update a roster entry.

#### Method signature
```php
public function updateUserRosterEntry($username, $jid, $nickname = null, $subscriptionType = SubscriptionType::BOTH, $groups)
```
#### Usage
```php
$result = $api->Users()->createUserRosterEntry('angelina', 'george', 'George Clooney', SubscriptionType::NONE, array('acquaintances'));
```