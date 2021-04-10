# File [`(root)`](./reference:(root)) `/profile.php`
This file generates a profile overview page for the currently logged in user.

The user needs to have the permission `Profile` and needs to be logged in to access this page.

## Structure

The page is structured in the following order:

|Submodule|Other dependencies|Description|
|-|-|-|
|Change_password| |A button to [`(root)`](./reference:(root)) [`/changepassword.php`](./reference:(root):changepassword.php)
|Show_profile_picture| |Displays a profile picture. More information at [`$U->getProfilePicture()`](./reference:$U->getProfilePicture). |Also a link to gravatar.com is provided to change the profile picture.|
|Add_google_login|Google oAuth is set up( [More information here](./manual:Set-up-oAuth-with-google))| 