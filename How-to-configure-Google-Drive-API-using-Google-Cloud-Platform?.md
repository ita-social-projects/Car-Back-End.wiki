# Google Cloud Platform Project setup
1. You need to have a Google profile with enough free space on Google drive that you can use for storing images.
2. Go to https://console.cloud.google.com/ using the profile.
3. Create a new project.
![](https://prnt.sc/11krvr2)
1. Enter the name of your project. Location - No organization. Submit the form.
![](https://prnt.sc/11krzxg)
2. After the project has been created select it as a default project. You will see a dashboard of the project.
![](https://prnt.sc/11ks30p)
# Google Drive API setup
1. Scroll down to the card with the name 'Getting started' and click on 'Explore and enable APIs'
![](https://prnt.sc/11ks9fm)
2. Click on 'Enable APIs and services'.
![](https://prnt.sc/11ksbl9)
3. In the search box enter 'Google Drive API'. Click on the result of the search.
![](https://prnt.sc/11ksdvc)
4. Click 'Enable'.
![](https://prnt.sc/11ksfku)
5. After enabling the API you will see such a screen.
![](https://prnt.sc/11kshbw)
# Google Drive API credentials creation
1. Click on 'Credentials' in the menu.
![](https://prnt.sc/11kslz3)
2. Click 'Create credentials' -> 'Service account'.
![](https://prnt.sc/11kuk14)
3. Enter the name of the service account. Click 'Create'.
![](https://prnt.sc/11kt3pc)
4. Select a role 'Owner'. Click 'Continue'.
![](https://prnt.sc/11kt62i)
5. Click 'Done'. You will see a screen with information about service accounts.
![](https://prnt.sc/11kt8oy)
6. Click on 'Manage service accounts'.
7. Click on the ellipsis and choose 'Manage keys'.
![](https://prnt.sc/11ktd1n)
8. Click on 'Create key' and choose JSON format. Create the key.
![](https://prnt.sc/11ktfgy)
9. A file with credentials will be automatically downloaded. 
# Adding credentials to the project
1. Open it and copy the content.
2. Paste it in Car.WebApi/wwwroot/Credentials/credential-google-drive.json instead of old credentials.
# Folder creation and configuration
1. Go to Google Drive https://www.google.com/drive/
2. Create a folder in your Google Drive. Open share window.
![](https://prnt.sc/11ktsqz)
3. Share the folder with a created service account.
![](https://prnt.sc/11ktwvv)
4. Open the folder. Copy the last part of the URL.
![](https://prnt.sc/11ku038)
5. Paste copied value in appsettings.Development.json instead of old RootFolder value. You can also change the name of the app in the settings.
![](https://prnt.sc/11ku26j)
6. Now you can use GoogleDriveService to upload/delete images in the folder.