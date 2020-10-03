The `Currencies` class contains an array of currency information, like currency codes, names and symbols. You may use any of the [Laravel Collection](https://laravel.com/docs/master/collections) methods statically on this class.

```php
return Currencies::where('code', 'GBP')->first();
```