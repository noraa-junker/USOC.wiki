# Function `$U->deleteUser(string $Id):bool`
* since [Pb2.5Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.5Bfx0)
* returns `bool`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/deleteUser.inc.php`](./reference:(root):includes:deleteUser.inc.php)

Deletes an user with a specific Id.

## Argumets
### `$Id`
The id of the user to delete.
## Return value
`True` if deleting the user succedded and `False` if not.

## Example
```PHP
$U->deleteUser(1);
```