# Function `$U->getSetting($name):string`
* since [Pb2.0Bfx0RCA](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0RCA)
* returns `string`
* in file [`/includes/getSetting.inc.php`](https://github.com/Case-Games/USOC/blob/master/includes/getSetting.inc.php)

Returns a setting value from the settings database table.

## Arguments
### `$name`
Name of the setting
## Return value
The value from the database.

## Example
```PHP
$U->getSetting("site.name");
```