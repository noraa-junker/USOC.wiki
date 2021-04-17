# File [`(root)`](./reference:(root)) `/register.php`

This file generates a register page. Users need to have the permission `Login` `Register`, the settings `login.register_open` and `login.login_open` need to be activated and no user should be logged in to access it. If the user don't have access an error message is shown.

## The form
The `post` form has following inputs:
|Label|Name|Type|Special flags
|-|-|-|-
|Username|U|text| 
|Mailadress|M|text| 
|Password|P|password| 
|Repeat password|PR|password| 
|(User standard)||submit| 

After submiting it redirects to [`(root)`](./reference:(root)) [`/login`](./reference:(root):login) [`/register.php`](./reference:(root):login:register.php)