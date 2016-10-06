## Authentication

All REST Endpoint are secured and must be authenticated. 
To authenticate with **php-openfire-rest-api** you should create an **AuthenticationToken** object, then you should pass it to the API constructor.

There are two ways to create an **AuthenticationToken** object:

- **[Basic HTTP Authentication][1]**
```php
$authenticationToken = new \Gnello\OpenFireRestAPI\AuthenticationToken('your_user', 'your_password');
```
- **Shared secret key**
```php
$authenticationToken = new \Gnello\OpenFireRestAPI\AuthenticationToken('your_secret_key');
```

[1]: https://en.wikipedia.org/wiki/Basic_access_authentication