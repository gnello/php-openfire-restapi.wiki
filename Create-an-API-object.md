To create an **API object** you must have previously defined an **[AuthenticationToken][1]** object, because it must be passed to the constructor along with the **host name** of Openfire Server and the **port number** of Openfire Admin Console in this way

```php
$api = new \Gnello\OpenFireRestAPI\API('your_host', 9090, $authenticationToken);
```

Now you're ready to start having fun!

[1]: https://github.com/gnello/php-openfire-restapi/wiki/Authentication