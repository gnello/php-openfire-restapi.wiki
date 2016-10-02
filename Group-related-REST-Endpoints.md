- [Retrieve all groups](#retrieve-all-groups) &mdash; Get all groups
- [Retrieve a group](#retrieve-a-group) &mdash; Get information over specific group
- [Create a group](#create-a-group) &mdash; Create a new group
- [Delete a group](#delete-a-group) &mdash; Delete a group
- [Update a group](#update-a-group) &mdash; Update/overwrite a group

## Retrieve all groups
Get all groups.

#### Method signature
```php
public function retrieveAllGroups()
```
#### Usage
```php
$result = $api->Groups()->retrieveAllGroups();
```

## Retrieve a group
Get information over specific group.

#### Method signature
```php
public function retrieveGroup($groupName)
```
#### Usage
```php
$result = $api->Groups()->retrieveGroup('celebrities');
```

## Create a group
Create a new group.

#### Method signature
```php
public function createGroup($name, $description)
```
#### Usage
```php
$result = $api->Groups()->createGroup('vip', 'very important person');
```

## Delete a group
Delete a group.

#### Method signature
```php
public function deleteGroup($groupName)
```
#### Usage
```php
$result = $api->Groups()->deleteGroup('vip');
```

## Update a group
Update/overwrite a group.

#### Method signature
```php
public function updateGroup($groupName, $name, $description)
```
#### Usage
```php
$result = $api->Groups()->updateGroup('vip', 'celebrities', 'very important person');
```