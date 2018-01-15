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
This **returns** the player's name.
___
### `PDMPlayer::setProperties`
```php
public function setProperties(array $properties, bool $update_if_existent = false, bool $hydrofoil = true)
```
##### `$properties` *`array<PDMProperty>`*
These are the instances of `[PDMProperty]` that will be set to the player.
##### `$update_if_existent` *`bool`*
This determines whether a property will be updated or ignored if it already exists. When set to `false` (the default), this will raise a warning and ignore the property. When set to `true`, it will log a notice and update the property. ([see `PDMPlayer::updateProperties`](#pdmplayerupdateproperties))
##### `$hydrofoil` *`bool`*
This is a hacky parameter that should only be used internally (this means that you shouldn't use it!). When set to `true`, it does not synchronize any of the properties with the provider no matter what. This should be achieved through setting the `no_sync` [`flag`] of the property to a truthy value.
##
This **returns** all of the player's properties.
___
### `PDMPlayer::updateProperties()`
```php
public function updateProperties(array $properties, bool $set_if_nonexistent = false, bool $hydrofoil = true)
```