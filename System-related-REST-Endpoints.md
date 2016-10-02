- [Retrieve all system properties](#retrieve-all-system-properties) &mdash; Get all system properties
- [Retrieve system property](#retrieve-system-property) &mdash; Get information over specific system property
- [Create a system property](#create-a-system-property) &mdash; Create a system property
- [Delete a system property](#delete-a-system-property) &mdash; Delete a system property
- [Update a system property](#update-a-system-property) &mdash; Update/overwrite a system property
- [Retrieve concurrent sessions](#retrieve-concurrent-sessions) &mdash; Get count of concurrent sessions

## Retrieve all system properties
Get all system properties.

#### Method signature
```php
public function retrieveAllSystemProperties()
```
#### Usage
```php
$result = $api->System()->retrieveAllSystemProperties();
```

## Retrieve system property
Get information over specific system property.

#### Method signature
```php
public function retrieveSystemProperty($propertyName)
```
#### Usage
```php
$result = $api->System()->retrieveSystemProperty('xmpp.domain');
```

## Create a system property
Create a system property.

#### Method signature
```php
public function createSystemProperty($propertyName, $propertyValue)
```
#### Usage
```php
$result = $api->System()->createSystemProperty('test.result', 'ok');
```

## Delete a system property
Delete a system property.

#### Method signature
```php
public function deleteSystemProperty($propertyName)
```
#### Usage
```php
$result = $api->System()->deleteSystemProperty('property_test');
```

## Update a system property
Update a system property.

#### Method signature
```php
public function updateSystemProperty($currentPropertyName, $propertyName, $propertyValue)
```
#### Usage
```php
$result = $api->System()->updateSystemProperty('xmpp.auth.anonymous', 'xmpp.auth.anonymous', 'false');
```

## Retrieve concurrent sessions
Get count of concurrent sessions.

#### Method signature
```php
public function retrieveConcurrentSessions()
```
#### Usage
```php
$result = $api->System()->retrieveConcurrentSessions();
```