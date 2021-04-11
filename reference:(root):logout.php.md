# File [`(root)`](./reference:(root)) `/logout.php`
This file logs the current logged-in user out. 

It destroys the current session, logs out from Google, unsets all cookies and sends a log out signal to all other open Tabs with the current website open. These tabs also redirect then to `logout.php`.

After a successful logout a message appears:

![Imgur](https://i.imgur.com/b0whGc3.png)