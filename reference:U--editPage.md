# Function `$U->editPage(string $content, string $name, string $code, int $online):bool`
* since [Pb2.4Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.4Bfx0)
* returns `bool`
* in file [`/includes/editPage.inc.php`](https://github.com/Case-Games/USOC/blob/master/includes/editPage.inc.php)

Edits a content page

## Argumets
### `$content`
Kind of the content.
### `$name`
Name of the page.
### `$code`
The new code of the page.
### `$online`
`1` if online, `0` if offline.
## Return value
`True` if page editing has succeded and `False` if page editing could't finish.

## Example
```PHP
$U->editPage("blog", "Test", "<p>test 2</p>", 0);
```