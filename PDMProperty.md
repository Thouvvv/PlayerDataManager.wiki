Instances of `\Thouv\PDM\PDMProperty` are where the data assigned to instances of [`PDMPlayer`](https://github.com/Thouvvv/PlayerDataManager/wiki/PDMPlayer) is stored. These properties can also contain flags to identify their characteristics.
___
### `Constructor`
```php
public function __construct(string $property_name, $value, array $flags = null)
```
##### `$property_name` *`string`*
This is the name of the property and is used to identify the instance.
##### `$value`
This is the value assigned to the property. It contains the "payload."
##### `$flags` *`array`*
These are the flags that can be used to give the property characteristics. They are in the form `[flag_name => flag_value]`.
___
### `PDMProperty::getPropertyName()`
This **returns** the property's name.
___
### `PDMProperty::getValue()`
This **returns** the property's value.
___
### `PDMProperty::setFlag()`
```php
public function setFlag(string $flag_name, $flag_value)
```
##### `$flag_name` *`string`*
The name of the [`flag`] that will be set.
##### `$flag_value`
The value of the [`flag`] that will be set.
___
### `PDMProperty::getFlag()`
```php
public function getFlag(string $flag_name)
```
##### `$flag_name` *`string`*
The name of the [`flag`] that will be returned.
##
This **returns** the specified [`flag`]'s value, or `null` if it doesn't exist.