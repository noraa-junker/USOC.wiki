# Function `$U->getProfilePicture($Username):string`
* since [Pb2.0Bfx0RCA](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0RCA)
* returns `string`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/getProfilePicture.inc.php`](./reference:(root):includes:functions:getProfilePicture.inc.php)

Returns a HTML code snippet which contains the Profile Picture of the currently logged in user.

The profile picture will be get from www.gravatar.com.

## Arguments
### `$Username`
Name of the user which profile picture should be returned.
## Return value
A HTML code like in the example below.

## Example
```PHP
$U->getProfilePicture("admin"); // "<img src='https://www.gravatar.com/avatar/{code}' />"
```