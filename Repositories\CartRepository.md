* **Source:** [src/Repositories/CartRepository.php](https://github.com/doublethreedigital/simple-commerce/blob/master/src/Repositories/CartRepository.php)
* **Interface:** [src/Contracts/CartRepository.php](https://github.com/doublethreedigital/simple-commerce/blob/master/src/Contracts/CartRepository.php)
* **Facade:** Cart

```php
$cart = Cart::find('84b28c73-3a04-478f-9447-68df026c44fe');

return $cart->toArray();
```

## `make()`
This method can be used to create a cart entry. It should be followed by the `->save()` method.

## `find(string $id)`
This method can be used to find an existing cart entry by the entry ID.

## `data(array $data = [])`
This method can be used to set/get data on the cart. 

## `save()`
This method should be used to do the initial save on a cart.

## `update(array $data, bool $mergeData = true)`
This method allows you to update the data on the cart. By default, it'll merge with existing data on the cart.

## `entry()`
This method will return an instance of a Statamic entry for the order.

## `toArray()`
This method will return an array with various bits of data.

## `billingAddress()`
This method returns the order's billing [address](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CAddress), it will return an `Address` object.

## `shippingAddress()`
This method returns the order's shipping [address](https://github.com/doublethreedigital/simple-commerce/wiki/Data%5CAddress), it will return an `Address` object.

## `redeemCoupon(string $code)`
This method can be used to redeem a coupon, with the coupon's slug/code.

## `markAsCompleted()`
This method should be used to complete a cart. It will send the relevant events and e-emails.

## `buildReceipt()`
This method can be used to create a [signed URL](https://laravel.com/docs/8.x/urls#signed-urls) for the customer to view their receipt.

## `calculateTotals()`
This method can be used to trigger a re-calculation of the cart, based on items, tax, shipping etc.