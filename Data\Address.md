**Parameters:**
* `name`
* `address`
* `city`
* `country`
* `zipCode`
* `shippingNote` (optional)

```php
return new Address('Joe Bloggs', '11 Hawthorn Ave', 'Govan', 'Scotland', 'G10 123');
```

## `toArray()`
This method will return the addresses properties as an array.

## `asString()`
This method will return the address as a string.

## `shippingNote()`
This method will return a shipping note, if one has been given.