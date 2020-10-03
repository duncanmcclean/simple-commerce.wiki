**Parameters:**
* `config`
* `handle`
* `webhookUrl`
* `redirectUrl`

```php
class CustomGateway extends BaseGateway implements GatewayContract
```

## `config()`
This method will return an array of configuration options for gateways.

## `handle()`
This method will return the handle of the gateway.

## `callbackUrl()`
This method will return the callback URL that a user should be redirected to after using an off-site gateway.

## `webhookUrl()`
This method will return the webhook URL.