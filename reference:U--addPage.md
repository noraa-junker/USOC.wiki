# Function `$U->addPage(string $content, string $name, string $code, int $authorID, string $date, int $online):bool`
* since [Pb2.4Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.4Bfx0)
* returns `bool`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/addPage.inc.php`](./reference:(root):includes:functions:addPage.inc.php)

Adds a content page

## Arguments
### `$content`
Kind of the content.
### `$name`
Name of the new page.
### `$code`
The code of the page.
### `$authorID`
Id of the author of the page.
### `$date`
The date of creation of the page.
### `$online`
`1` if online, `0` if offline.
## Return value
`True` if page adding has succeeded and `False` if page adding couldn't finish.

## Example
```PHP
$U->addPage("blog", "Test", "<p>test</p>", 1, date("Y-m-d"), 1);
```