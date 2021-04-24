# Function `$U->getNewestVersion():array`
* since [Pb2.4Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.4Bfx0)
* returns `array`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/getNewestVersion.inc.php`](./reference:(root):includes:getNewestVersion.inc.php)

Returns the newest version of USOC.

It asks the GitHub API for the newest Version of `Case-Games/USOC`.

## Arguments
None.
## Return value
`["Name" => String|Bool, "Code" => Int, "URL" => String|Bool]`

If getting the version didn't succeed every value is set to `false`.

Return an array with the following keys:
### Name
Full name of the version (i.e. Pb2.4Bfx0).
### Code
The code of the version (i.e. 20240900).
### URL
URL to the download page.
## Example
```PHP
$U->getNewestVersion(); // ["Name" => "Pb2.4Bfx0", "Code" => 20240900, "URL" => "https://github.com/Case-Games/USOC/releases/tag/Pb2.4Bfx0"]
```