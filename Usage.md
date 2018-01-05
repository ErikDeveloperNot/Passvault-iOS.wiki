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
Account Details - When an account is selected the following options are available  
 
6. Copy Password, copies the current password to the iOS clipboard  
7. Copy Old Password, copies the previous password to the iOS clipboard  
8. Open URL, if a URL was specified for the account this will first copy the current password to the iOS clipboard, and then attempt to open the URL in Safari. If the account does not have a URL this option will not be available  
9. Edit Account, pull up the [Account Edit Screen](#account-edit-screen)  


### Settings Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/Settings_iphone8spacegrey_portrait.png]]  

***  
General Options,

1. Sort MRU means to sort accounts by the account accessed most often. If this is turned off sorting will be alphabetically  
2. Saving the encryption key will bypass prompting for the master password at login and go straight to the accounts screen  
3. Days before purging specifies how long an account remains in the database after it is deleted, however it will not be visible in the accounts screen. The reason for this is if sync is used this gives a buffer of time to keep the account around to sync it to the server so other devices will be able to pull down the delete. If sync is not used this value can be set to 0, which will purge deleted accounts immediately. This should be set according to how often a device syncs with the server  
4. General Options tab selector  

***  
Generator Options,  

5. Include lower case letters in generated passwords  
6. Include upper case letters in generated passwords  
7. Include digits in generated passwords  
8. Specify the length of a generated password  
9. Specify which special characters are allowed in a generated password  
10. Generator Options tab selector  

***  
Sync Options, this screen will change depending on whether or not a sync account is setup  

11. If an account is not setup an email can be specified which is used as a username on the sync server. If an account is already setup this will be a non editable field with the email address of the account  
12. If an account is not setup a password can be entered for the account. _For security reasons this password should not be the same as the master password_. If an account is already setup this will be a non editable field with the masked password  
13. Depending if a sync account is setup this button will be either 'Create', or 'Delete'. Create will attempt to create a new sync account with the specified email/password. If an account already exists with this email the creation will fail. Delete will do 2 things, remove the sync account from this device, and delete the account on the sync server so other devices configured with the same sync account will no longer be able to use it.  
14. Depending if a sync account is setup this button will be either 'Configure', or 'Remove'. Configure will configure the device to use an existing sync account with the email/password specified. Note if the account does not exist on the sync server, or the wrong password is specified no error is returned for security reasons. Instead when attempting to sync accounts the process will fail. Use 'Configure' to setup other devices to use a sync account already created on the sync server. Remove will remove the sync account configuration from the device, but not delete the sync account on the sync server. This way other devices configured with this sync account can continue to use it  
15. Sync Options tab selector  

### Account Creation Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/AddAccount_iphone8spacegrey_portrait.png]]
1. A unique account name  
2. Account username  
3. Optional account URL  
4. Either manually enter a password and then confirm it, or use the generator  
5. Generate a random password  
6. Override the password generator options. Note this does not set this options as the new default options, that needs to be done from the [Settings Screen](#settings-screen). This will just change the options for generating this password  
7. Cancel account creation  
8. Save account  

### Account Edit Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/EditScreen_iphone8spacegrey_portrait.png]]
1. Username  
2. Optional URL  
3. A password can either be manually updated, or a new generated password can be created  
4. Generate a random password  
5. Override the password generator options. Note this does not set this options as the new default options, that needs to be done from the [Settings Screen](#settings-screen). This will just change the options for generating this password  
6. Cancel editing without saving  
7. Delete account  
8. Save account updates  
 
### Recover Account Screen
[[https://github.com/ErikDeveloperNot/Passvault-iOS/blob/master/img/DecryptPopup_iphone8spacegrey_portrait.png]]
1. If an account is locked, see [Accounts Screen](#accounts-screen), selecting the locked account will bring up the 'Account Password Recovery' popup. Within this popup are the options to 'Delete', 'Decrypt', or 'Cancel'. 
* Delete, will delete the account  
* Decrypt, will present another popup giving a chance to enter the master password used to create this account. If the correct password is entered the account will be unlocked and setup to use the current master password. If the incorrect password is entered the account will remain locked  
* Cancel, leave the account in the locked state  

