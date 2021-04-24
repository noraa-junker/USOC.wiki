# Function `$U->getPermissionName($level):string|array`
* since [Pb2.5Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.5Bfx0)
* returns `string|array`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/getPermissionName.inc.php`](./reference:(root):includes:getPermissionName.inc.php)

Gets the name of a permission level.

## Arguments
### `$level`
The level code or `-1` for an array with all names.
## Return value
The name of the permission level or an array with the names of all permission levels.

## Example
```PHP
$U->getPermissionName(0); // Visitor
```