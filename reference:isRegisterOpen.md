# Function `isRegisterOpen()`
```Diff
- Obsolete function!
```
* since [Pb2.0Bfx0RCA](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0RCA)
* Obsolete since [Pb2.5Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.5Bfx0). Got replaced by [`$U->isRegisterOpen()`](https://github.com/Case-Games/USOC/wiki/reference%3AU--isRegisterOpen)

This function checks if the sessionuser can access the registration page.

For true following things need to be true:
* `$_SESSION["User_ID"]` needs **not** to be set (User not logged in).
* Setting `login.register_open` needs to be set to on.
* Setting `login.login_open` needs to be set to on.

## Arguments
None
## Return value
True if registrarion is open, False if not.
## Example
```PHP
isRegisterOpen();
```