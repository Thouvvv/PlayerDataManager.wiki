Instances of `\Thouv\PDM\PDMPlayer` are the main entities that make up this plugin. Each player has its own properties ([`PDMProperty`]).
___
### `Constructor`
```php
public function __construct(string $name, bool $sync)
```
##### `$name` *`string`*
This is the name of the player and is used to identify the instance.
##### `$sync` *`bool`*
This determines whether or not the player (and by extension its properties) will be stored in the provider. If `enable-sync` is falsy in the [`configuration`], this will be forcefully set to `false`. If no value is provided, this will default to the value of `enable-sync` in the [`configuration`] (`true` if such value is truthy, `false` if it is falsy).
___
### `PDMPlayer::getName()`
This method will **return** the player's name.
___
### `PDMPlayer::setProperties()`
```php
public function setProperties(array $properties, bool $update_if_existent = false, bool $hydrofoil = true)
```
##### `$properties` *`array<PDMProperty>`*
These are the instances of [`PDMProperty`] that will be set to the player.
##### `$update_if_existent` *`bool`*
This determines whether a property will be updated or ignored if it already exists. When set to `false` (the default), attempting to set an existent property will raise a warning and ignore the property. When otherwise set to `true`, it will log a notice and update the property. ([see `PDMPlayer::updateProperties()`](#pdmplayerupdateproperties)).
##### `$hydrofoil` *`bool`*
This is a hacky parameter that is and should only be used internally (this means that you shouldn't use it!). When set to `true`, it does not synchronize any of the properties with the provider no matter what. The proper way of achieving this is setting the `no_sync` [`flag`] of the property to a truthy value.
##
This method will **return** all of the player's properties.
___
### `PDMPlayer::updateProperties()`
```php
public function updateProperties(array $properties, bool $set_if_nonexistent = false, bool $hydrofoil = true)
```
##### `$properties` *`array<PDMProperty>`*
These are the instances of [`PDMProperty`] that will be updated.
##### `$set_if_nonexistent` *`bool`*
This determines whether a property will be set or ignored when it does not exist. When set to `false` (the default), attempting to update a nonexistent property will raise a warning and ignore the property. When otherwise set to `true`, it will log a notice and set the property ([see `PDMPlayer::setProperties()`](#pdmplayersetproperties)).
##### `$hydrofoil` *`bool`*
This is a hacky parameter that is and should only be used internally (this means that you shouldn't use it!). When set to `true`, it does not synchronize any of the properties with the provider no matter what. The proper way of achieving this is setting the `no_sync` [`flag`] of the property to a truthy value.
##
This method will **return** all of the player's properties.
___
### `PDMPlayer::unsetProperties()`
```php
public function unsetProperties(array $property_names)
```
##### `$property_names` *`array<string>`*
These are the name of the properties that will be unset. ([See `utils\PropertyUtils::propertyToPropertyName()`] on how to achieve this.)
##
This method will **return** all of the player's properties.
___
### `PDMPlayer::getProperties()`
```php
public function getProperties(array $conditions = null)
```
##### `$conditions` *`array<array<string, array>>`*
When this is `null`, the method will **return** all of the player's properties. Otherwise, this is an array that dictates which properties should be returned. It is in the form `[flag_name => [whitelist|blacklist, [value1, value2, value3, ...]], flag_name => [whitelist|blacklist, [value1, value2, value3, ...]], ...]`. When set to `whitelist` mode (`[flag_name => [whitelist, [value1, value2, value3, ...]]]`), this will **return** all of the properties whose `$flag_name` [`flag`] is one of `value1`, `value2`, or `value3`. When otherwise set to `blacklist` mode (`[flag_name => [blacklist, [value1, value2, value3, ...]]]`), this will **return** all the properties whose `$flag_name` [`flag`] is *not* one of `value1`, `value2`, or `value3`.
### `PDMPlayer::getProperty()`
```php
public function getProperty(string $property_name)
```
##### `$property_name` *`string`*
This is the name of the property that will be returned.
##
This method will **return** the instance of [`PDMProperty`] with name `$property_name`.