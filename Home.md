# PlayerDataManager
**PlayerDataManager** is a [PocketMine](https://github.com/pmmp/PocketMine-MP) plugin that allows developers to store data in a central place throughout a server. This data comes in the form of properties ([`PDMProperty`](https://github.com/Thouvvv/PlayerDataManager/wiki/PDMProperty)) that are assigned to players ([`PDMPlayer`](https://github.com/Thouvvv/PlayerDataManager/wiki/PDMPlayer)). Our flexible API lets any plugin access or set any player's properties.
> PDM is an acronym for **PlayerDataManager** that is used throughout the API and this documentation
___
## Getting started
You can get PDM's instance this way:
```php
PlayerDataManager::getInstance();
```
##
*The rest of the documentation will assume `$pdm` to be the above and `$player` to be an instance of `\pocketmine\Player`.*
___
## Registering a player
```php
$pdm->registerPlayer($player->getName());
```
##
*The rest of the documentation will assume `$pdm_player` to be the above, an instance of `PDMPlayer`.*
##
*[PlayerDataManager documentation](https://github.com/Thouvvv/PlayerDataManager/wiki/PlayerDataManager)*
___
## Setting properties
```php
$pdm_player->setProperties([PDMPropertyFactory::makeProperty("property name", "property value")]);

$pdm_player->setProperties(PDMPropertyFactory::makeProperties(["last join" => time(), "money" => 810000000]));
```
##
*[PDMPlayer documentation](https://github.com/Thouvvv/PlayerDataManager/wiki/PDMPlayer)*

*[PDMPropertyFactory documentation]*
___
## Fetching properties
```php
$property = $pdm_player->getProperty("property name");
echo $property->getPropertyName() . " ::: " . $property->getValue();
// property name ::: property value
```
##
*[PDMProperty documentation](https://github.com/Thouvvv/PlayerDataManager/wiki/PDMProperty)*
___
These are the very basic features of this plugin, check out each class's documentation to learn about MySQL synchronization, property flags, conditional fetching of properties, and more!
##
**[PlayerDataManager](https://github.com/Thouvvv/PlayerDataManager/wiki/PlayerDataManager)**

**[PDMPlayer](https://github.com/Thouvvv/PlayerDataManager/wiki/PDMPlayer)**

**[PDMPropertyFactory]**

**[PDMProperty](https://github.com/Thouvvv/PlayerDataManager/wiki/PDMProperty)**

**[utils\PropertyUtils]**

**[provider\PDMProvider]**

**[Configuration]**