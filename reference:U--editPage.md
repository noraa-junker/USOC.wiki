# Function `$U->editPage(string $content, string $name, string $code, int $online):bool`
* since [Pb2.4Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.4Bfx0)
* returns `bool`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/editPage.inc.php`](./reference:(root):includes:functions:editPage.inc.php)

Edits a content page

## Arguments
### `$content`
Kind of the content.
### `$name`
Name of the page.
### `$code`
The new code of the page.
### `$online`
`1` if online, `0` if offline.
## Return value
`True` if page editing has succeeded and `False` if page editing couldn't finish.

## Example
```PHP
$U->editPage("blog", "Test", "<p>test 2</p>", 0);
```