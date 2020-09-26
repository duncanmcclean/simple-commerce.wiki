* **Source:** [src/Repositories/CartRepository.php](https://github.com/doublethreedigital/simple-commerce/blob/master/src/Repositories/CartRepository.php)
* **Interface:** [src/Contracts/CartRepository.php](https://github.com/doublethreedigital/simple-commerce/blob/master/src/Contracts/CartRepository.php)
* **Facade:** Cart

## `make()`

## `find(string $id)`

## `data(array $data = [])`

## `save()`

## `update(array $data, bool $mergeData = true)`

## `entry()`

## `toArray()`

## `redeemCoupon(string $code)`

## `markAsCompleted()`

## `buildReceipt()`
This method can be used to create a [signed URL](https://laravel.com/docs/8.x/urls#signed-urls) for the customer to view their receipt.

## `calculateTotals()`
This method can be used to trigger a re-calculation of the cart, based on items, tax, shipping etc.