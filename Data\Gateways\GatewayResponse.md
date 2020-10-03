**Parameters:**
* `success`
* `data`
* `checkoutUrl` (optional)

```php
public function purchase(GatewayPurchase $data): GatewayResponse
```

```php
return new GatewayResponse(true, ['payment_id' => 122333444]);
```

## `success()`
This method will return a boolean of whether the action was successful or not.

## `data()`
This method will return data returned by the gateway.

## `checkoutUrl()`
This method will return the checkout URL provided by the gateway, mainly used for off-site gateways.

## `error()`
This method is a setter/getter. If you pass an error message into the method, it will set an error on the object. However, if you don't pass an error message, the currently set one will be returned.