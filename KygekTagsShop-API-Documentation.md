## Introduction

**Welcome to the KygekTagsShop plugin API documentation!**

This API documentation is made for developers who wants to extend the KygekTagsShop plugin or create new addons or plugins that depends on the KygekTagsShop plugin. We know that API should be documented clearly to maximize uses, therefore we create this API documentation. We do not use automatic API documentor because we want to give the best API documentation quality for developers.

Please note that this API documentation will get updated for every stable version. Developers should check this page regularly for any additions, modifications, deprecations or removals.

## API Class Synopsis

```php
class TagsActions {

    /* Constants */
    public const API_VERSION = 1.0;

    /* Properties */
    private Kygekraqmak\KygekTagsShop\TagsShop $plugin;
    private array $config;
    private pocketmine\utils\Config $data;
    private bool $economyEnabled;
    private pocketmine\plugin\Plugin|null $economyAPI;

    /* Constructor */
    public function __construct();

    /* Methods */
    public function getAllTags() : ?array;
    public function getTagPrice(int $tagid) : ?int;
    public function getTagName(int $tagid) : ?string;
    public function tagExists(int $tagid) : bool;
    public function playerHasTag(pocketmine\Player $player) : bool;
    public function getPlayerTag(pocketmine\Player $player) : ?int;
    public function unsetPlayerTag(pocketmine\Player $player) : void;
    public function setPlayerTag(pocketmine\Player $player, int $tagid) : void;
    public function getAPIVersion() : float;
    public function getData(pocketmine\Player $player) : int;
    public function setData(pocketmine\Player $player, int $tagid) : void;
    public function removeData(pocketmine\Player $player) : void;
    public function getAllData(bool $keys = false) : array;
    public function reloadData() : void;
    public function saveData() : void;
    public function getDataLocation() : string;

}
```

## Starting Guide

To make plugin or addon dependent with KygekTagsShop, developers should include KygekTagsShop as `depend` or `softdepend` in `plugin.yml`. When using `softdepend`, developers should check whether the KygekTagsShop plugin enabled by calling the method below inside the `onEnable()` method:

```php
$this->getServer()->getPluginManager()->getPlugin("KygekTagsShop");
```

The above method returns `null` if KygekTagsShop plugin not found and returns an instance of `Kygekraqmak\KygekTagsShop\TagsShop` class if found.

To access the API class, developers need to call the static method below:

```php
Kygekraqmak\KygekTagsShop\TagsShop::getAPI();
```

## Constants

### [PUBLIC] `API_VERSION`
```php
API_VERSION = 1.0
```
The KygekTagsShop API version

## Properties

### [PRIVATE] `$plugin`
```php
TagsShop $plugin
```
The `Kygekraqmak\KygekTagsShop\TagsShop` class

<hr>

### [PRIVATE] `$config`
```php
array $plugin
```
The KygekTagsShop configuration file in YAML (`pocketmine\utlis\Config::getAll()`)

<hr>

### [PRIVATE] `$data`
```php
pocketmine\utils\Config $data
```
The KygekTagsShop database file in JSON (`pocketmine\utils\Config`)

<hr>

### [PRIVATE] `$economyEnabled`
```php
bool $economyEnabled
```
Whether economy mode is enabled (EconomyAPI plugin enabled)

<hr>

### [PRIVATE] `$economyAPI`
```php
pocketmine\plugin\Plugin|null $economyAPI
```
The `pocketmine\plugin\Plugin` class, including EconomyAPI main class\
`null` if EconomyAPI plugin not enabled

## Methods

### [PUBLIC] `__construct()`
```php
__construct()
```
`Kygekraqmak\KygekTagsShop\TagsActions` class constructor (Internal use only!)

<hr>

### [PUBLIC] `getAllTags()`
```php
getAllTags() : ?array
```
Get tags in config file\
Returns an multidimensional associative array (`ID => [tag => price]`) or `null` if there are no tags\
ID always starts from `0` and is ordered as that of in config file
#### Returns
- `null|array`

<hr>

### [PUBLIC] `getTagPrice()`
```php
getTagPrice(int $tagid) : ?int
```
Get price of a tag\
Returns null if:
- EconomyAPI plugin is not installed or enabled, and/or
- tag ID doesn't exists
#### Parameters
- `int` `$tagid`
#### Returns
- `null|int`

<hr>

### [PUBLIC] `getTagName()`
```php
getTagName(int $tagid) : ?string
```
Get tag display\
Returns null if tag ID doesn't exists
#### Parameters
- `int` `$tagid`
#### Returns
- `null|string`

<hr>

## Coming Soon