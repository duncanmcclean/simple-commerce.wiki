The `Countries` class contains an array of country ISOs and names. You may use any of the [Laravel Collection](https://laravel.com/docs/master/collections) methods statically on this class.


```php
return Countries::where('iso', 'GB')->first();
```