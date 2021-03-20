# Variable `$U->modded`
* since [Pb2.0Bfx0RCA](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0RCA)
* contains `bool`
* in file [`/includes/class.inc.php`](https://github.com/Case-Games/USOC/blob/master/includes/class.inc.php)

`True` if the version of USOC is modded and `False` when not. This doen't give you a guarantee, because the modded needs to tweak this at it's own.

## Example
```PHP
echo $U->modded; // False
```