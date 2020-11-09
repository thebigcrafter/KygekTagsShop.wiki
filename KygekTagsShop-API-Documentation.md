API Class Synopsis

```php
class TagsActions {

    /* Constants */
    public const API_VERSION = 1.0;

    /* Properties */
    private Kygekraqmak\KygekTagsShop\TagsShop $plugin;
    private array $config;
    private array $data;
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