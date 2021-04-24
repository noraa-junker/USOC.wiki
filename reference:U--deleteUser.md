# Function `$U->deleteUser(string $Id):bool`
* since [Pb2.5Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.5Bfx0)
* returns `bool`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/deleteUser.inc.php`](./reference:(root):includes:functions:deleteUser.inc.php)

Deletes an user with a specific Id.

## Arguments
### `$Id`
The id of the user to delete.
## Return value
`True` if deleting the user succeeded and `False` if not.

## Example
```PHP
$U->deleteUser(1);
```