# Usage
---
[Login Screen](#login-screen)  
[Accounts Screen](#accounts-screen)  
[Settings Screen](#settings-screen)  
[Account Creation Screen](#account-creation-screen)  
[Account Edit Screen](#account-edit-screen)   
[Recover Account Screen](#recover-account-screen)  


### Login Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/login_iphone8spacegrey_portrait.png]]
1. Enter a master password at the login screen. There is no validation of the password entered. This password is used to generate an encryption key that will be used to encrypt passwords. If a password of "password" is entered at login, an account created, and then at next login a password of "password2" is used, the previous account created will be locked. More on this in the Accounts screen.

### Accounts Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/AccountsScreen_iphone8spacegrey_portrait.png]]
1. A padlock means that an account is locked. The reason for this is the master password entered at login is not the same as the master password used to create or edit the account. There are two reasons this would happen, the wrong master password was used at login, or the account was sync'd from another device that used a different master password. If the wrong master password was entered at login go back to the login screen and enter the correct one. If the account was created with a different master password it can be recovered, check the [Recover Account Screen](#recover-account-screen)  
2. Pull up the [Account Creation Screen](#account-creation-screen)  
3. Pull up the [Settings Screen](#settings-screen)  
4. If synchronized is enabled this will kick off a sync process where new, or modified accounts are sent to the sync server, and any new of modified accounts present on the server, but not this device are pulled down  
5. Pull up the Passvault iOS information screen  

***  
Account Details - If an account is selected the following options are available  
6. Copy Password, copies the current password to the iOS clipboard  
7. Copy Old Password, copies the previous password to the iOS clipboard  
8. Open URL, if a URL was specified for the account this will first copy the current password to the iOS clipboard, and then attempt to open the URL in Safari. If the account does not have a URL this option will not be available  
9. Edit Account, pull up the [Account Edit Screen](#account-edit-screen)  


### Settings Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/Settings_iphone8spacegrey_portrait.png]]

### Account Creation Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/AddAccount_iphone8spacegrey_portrait.png]]

### Account Edit Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/EditScreen_iphone8spacegrey_portrait.png]]

### Recover Account Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/DecryptPopup_iphone8spacegrey_portrait.png]]
