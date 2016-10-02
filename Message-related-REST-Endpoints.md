## Send a broadcast message
Send a broadcast/server message to all online users.

#### Method signature
```php
public function sendBroadcastMessage($body)
```
#### Usage
```php
$result = $api->Messages()->sendBroadcastMessage('Hi everybody!');
```