* **Source:** [src/Repositories/CouponRepository.php](https://github.com/doublethreedigital/simple-commerce/blob/master/src/Repositories/CouponRepository.php)
* **Interface:** [src/Contracts/CouponRepository](https://github.com/doublethreedigital/simple-commerce/blob/master/src/Contracts/CouponRepository.php)
* **Facade:** Coupon

```php
$coupon = Coupon::find('84b28c73-3a04-478f-9447-68df026c44fe');

return $coupon->toArray();
```

## `all()`
This method returns a Laravel Collection of all coupon entries.

## `make()`
This method can be used to create a cart entry. It should be followed by the `->save()` method.

## `find(string $id)`
This method finds a coupon with its entry ID.

## `findByCode(string $code)`
This method finds a coupon with its code.

## `save()`
This method should be used to do the initial save on a coupon.

## `update(array $data, bool $mergeData = true)`
This method allows you to update the data on the cart. By default, it'll merge with existing data on the cart.

## `entry()`
This method will return an instance of a Statamic entry for the coupon.

## `toArray()`
This method will return an array with various bits of data.

## `isValid($order)`
This method can be used to check if a coupon is valid for a specific order.

## `redeem()`
This method will redeem a coupon. This is the method that is called at the end of the checkout process.