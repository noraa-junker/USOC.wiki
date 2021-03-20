# Class `U`
* since [Pb2.0Bfx0RCA](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0RCA)
* in file [`/includes/class.inc.php`](https://github.com/Case-Games/USOC/blob/master/includes/class.inc.php)

This class is the main class of USOC.

## Manual

### Usage

You need to include [`configuration.php`](./reference:configuration.php) first, then `includes/class.inc.php` and last initialize the class with [`newClass()`](./reference:newClass()).

After that you can access all the functions and variables defined in `U` via `$U`.

### Technical implementation

This class imports a function if the function is called. This is for saving resources. It's importing from `includes/functionname.inc.php`. It's usually not allowed to import functions via including the file. That's only allowed if the function needs to parse difficult strings (like blobs), because the call function of `U` can't handle them.

### Write new function for `U`

For example creating a function called `examplePrint()`

1.  Create a file called `examplePrint.inc.php` in `/includes`
2.  Define function `examplePrint()`
3.  Create PHPDoc blocks for the file and for the function. Just look at the other files for examples

# Reference

Look at the [reference index](./reference:index)