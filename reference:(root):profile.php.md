# File [`(root)`](./reference:(root)) `/profile.php`
This file generates a profile overview page for the currently logged in user.

The user needs to have the permission `Profile` and needs to be logged in to access this page.

## Structure

The page is structured in the following order:

|Submodule|Other dependencies|Description|
|-|-|-|
|Change_password| |A button to [`(root)`](./reference:(root)) [`/changepassword.php`](./reference:(root):changepassword.php)
|Show_profile_picture| |Displays a profile picture. More information at [`$U->getProfilePicture()`](./reference:$U->getProfilePicture). |Also a link to gravatar.com is provided to change the profile picture.|
|Add_google_login|Google oAuth is set up( [More information here](./manual:Set-up-oAuth-with-google))|Shows a button that allows users to add Google Login to their login options. If they already did this they get a button, where they can disconnect their Google Account.|
|Add_2FA|Setting `2fa.enabled` needs to be activated.|People can connect or disconnect their 2FA acccount with Google Authenticator.|
|Delete_account||User can delete his account.|

![Imgur](https://i.imgur.com/CmARPk2.png)