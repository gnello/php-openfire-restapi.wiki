- [Retrieve all chat rooms](#retrieve-all-chat-rooms) &mdash; Get all chat rooms
- [Retrieve a chat room](#retrieve-a-chat-room) &mdash; Get information over specific chat room
- [Retrieve chat room participants](#retrieve-chat-room-participants) &mdash; Get all participants with a role of specified room
- [Retrieve chat room occupants](#retrieve-chat-room-occupants) &mdash; Get all occupants (all roles/affiliations) of a specified room
- [Create a chat room](#create-a-chat-room) &mdash; Create a new chat room
- [Delete a chat room](#delete-a-chat-room) &mdash; Delete a chat room
- [Update a chat room](#update-a-chat-room) &mdash; Update a chat room
- [Add user with role to chat room](#add-user-with-role-to-chat-room) &mdash; Add a new user with role to a room
- [Add group with role to chat room](#add-group-with-role-to-chat-room) &mdash; Add a new group with role to a room
- [Delete a user from a chat room](#delete-a-user-from-a-chat-room) &mdash; Remove a room user role
- [Delete group from a chat room](#delete-group-from-a-chat-room) &mdash; Remove a room group role

## Retrieve all chat rooms
Get all chat rooms.

#### Method signature
```php
public function retrieveAllChatRooms($servicename = 'conference', $type = 'public', $search = null)
```
#### Usage
```php
$result = $api->ChatRooms()->retrieveAllChatRooms();
```

## Retrieve a chat room
Get information over specific chat room.

#### Method signature
```php
public function retrieveChatRoom($roomName, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->retrieveChatRoom('Epicureans');
```

## Retrieve chat room participants
Get all participants with a role of specified room.

#### Method signature
```php
public function retrieveChatRoomParticipants($roomName, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->retrieveChatRoomParticipants('Epicureans');
```

## Retrieve chat room occupants
Get all occupants (all roles/affiliations) of a specified room.

#### Method signature
```php
public function retrieveChatRoomOccupants($roomName, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->retrieveChatRoomOccupants('Epicureans');
```

## Create a chat room
Create a new chat room.

#### Method signature
```php
public function createChatRoom(Payloads\ChatRoomPayload $payload, $servicename = 'conference')
```
#### Usage
```php
$payload = new \Gnello\OpenFireRestAPI\Payload\ChatRoom();

$payload->setRoomName('myfirstchatroom');
$payload->setNaturalName('my_first_chat_room');
$payload->setDescription('This is my first chat room!');
$payload->setAdmins(array('admin'));
$payload->setOutcastGroups(array('outcast1','outcast2'));
$payload->setCanAnyoneDiscoverJID(false);
$payload->setCanOccupantsChangeSubject(false);
$payload->setPassword('12345');

$result = $api->ChatRooms()->createChatRoom(payload);
```

## Delete a chat room
Delete a chat room.

#### Method signature
```php
public function deleteChatRoom($roomName, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->deleteChatRoom('Epicureans');
```

## Update a chat room
Update a chat room.

#### Method signature
```php
public function updateChatRoom($roomName, Payloads\ChatRoomPayload $payload, $servicename = 'conference')
```
#### Usage
```php
$payload = new \Gnello\OpenFireRestAPI\Payload\ChatRoom();

$payload->setRoomName('myfirstchatroom_modified');
$payload->setNaturalName('my_first_chat_room_modified');
$payload->setDescription('This is my first chat room modified!');
$payload->setAdmins(array('admin'));
$payload->setOutcastGroups(array('outcast1','outcast2'));
$payload->setCanAnyoneDiscoverJID(true);
$payload->setCanOccupantsChangeSubject(true);
$payload->setPassword('12345');

$result = $api->ChatRooms()->updateChatRoom('myfirstchatroom', payload);
```

## Add user with role to chat room
Add a new user with role to a room.

#### Method signature
```php
public function addUserWithRoleToChatRoom($roomName, $roles, $name, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->addUserWithRoleToChatRoom('Epicureans', 'disciple', 'amafinio');
```

## Add group with role to chat room
Add a new group with role to a room.

#### Method signature
```php
public function addGroupWithRoleToChatRoom($roomName, $roles, $name, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->addGroupWithRoleToChatRoom('Epicureans', 'disciple', 'young');
```

## Delete a user from a chat room
Remove a room user role.

#### Method signature
```php
public function deleteUserFromChatRoom($roomName, $roles, $name, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->deleteUserFromChatRoom('Epicureans', 'disciple', 'amafinio');
```

## Delete group from a chat room
Remove a room group role.

#### Method signature
```php
public function deleteGroupFromChatRoom($roomName, $roles, $name, $servicename = 'conference')
```
#### Usage
```php
$result = $api->ChatRooms()->deleteGroupFromChatRoom('Epicureans', 'disciple', 'young');
```