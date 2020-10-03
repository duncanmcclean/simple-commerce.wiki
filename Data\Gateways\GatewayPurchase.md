**Parameters:**
* `request`
* `order`

```php
public function purchase(GatewayPrep $data): GatewayResponse
```

## `request()`
This method will return a Laravel Request object.

## `order()`
This method will return the entry of the passed in order.

## `cart()`
This method will return an instance of CartRepository for the passed in order.