# Function `$U->versionNameToCode(string $name):int`
* since [Pb2.4Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.4Bfx0)
* returns `int`
* in file [`/includes/versionNameToCode.inc.php`](https://github.com/Case-Games/USOC/blob/d473461102a51513919b1a1ccd2c17be511934d1/includes/versionNameToCode.inc.php)

Converts a name of a [CGS0002](https://wiki.casegames.ch/doku.php?id=standards:0002:v1) version to a version code ([CGS0004](https://wiki.casegames.ch/doku.php?id=standards:0002:v1))

## Argumets
### `$name`
The version identifier name. 
## Return value
The number identifier code

## Example
```PHP
echo $U->versionNameToCode("Pb2.3Bfx2"); // 20230902
```