# Function `$U->deletePage(string $content, string $name):bool`
* since [Pb2.3Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.3Bfx0)
* returns `bool`
* in file in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/deletePage.inc.php`](./reference:(root):includes:functions:deletePage.inc.php)

Deletes a content page

## Arguments
### `$content`
Kind of the content.
### `$name`
Name of the page to delete.
## Return value
`True` if page got deleted. False if not.

## Example
```PHP
$U->deletePage("blog", "Test");
```