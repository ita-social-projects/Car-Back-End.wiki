# Google Cloud Platform Project setup
1. You need to have a Google profile with enough free space on Google drive that you can use for storing images.
2. Go to https://console.cloud.google.com/ using the profile.
3. Create a new project.

![](https://i.ibb.co/1JQhZzv/L7-Ha6-RO-Qs-Oqbqe-NLEUTn-Q.png)

4. Enter the name of your project. Location - No organization. Submit the form.

![](https://i.ibb.co/R2rRpFh/image.png)

5. After the project has been created select it as a default project. You will see a dashboard of the project.

![](https://i.ibb.co/YNMc70D/image.png)

# Google Drive API setup
1. Scroll down to the card with the name 'Getting started' and click on 'Explore and enable APIs'

![](https://i.ibb.co/s5Pwn4m/image.png)

2. Click on 'Enable APIs and services'.

![](https://i.ibb.co/SV988ps/image.png)

3. In the search box enter 'Google Drive API'. Click on the result of the search.

![](https://i.ibb.co/njmq3HN/image.png)

4. Click 'Enable'.

![](https://i.ibb.co/9yqxrbT/image.png)

5. After enabling the API you will see such a screen.

![](https://i.ibb.co/7S8mND3/image.png)

# Google Drive API credentials creation
1. Click on 'Credentials' in the menu.

![](https://i.ibb.co/0CyY4Tz/image.png)

2. Click 'Create credentials' -> 'Service account'.

![](https://i.ibb.co/VY8WJsX/image.png)

3. Enter the name of the service account. Click 'Create'.

![](https://i.ibb.co/qMydD2F/image.png)

4. Select a role 'Owner'. Click 'Continue'.

![](https://i.ibb.co/ZcG0vvr/image.png)

5. Click 'Done'. You will see a screen with information about service accounts.

![](https://i.ibb.co/FqtbG73/image.png)

6. Click on 'Manage service accounts'.
7. Click on the ellipsis and choose 'Manage keys'.

![](https://i.ibb.co/C1J4srr/image.png)

8. Click on 'Create key' and choose JSON format. Create the key.

![](https://i.ibb.co/ncRwHX6/image.png)

9. A file with credentials will be automatically downloaded. 
# Adding credentials to the project
1. Open it and copy the content.
2. Paste it in Car.WebApi/wwwroot/Credentials/credential-google-drive.json instead of old credentials.
# Folder creation and configuration
1. Go to Google Drive https://www.google.com/drive/
2. Create a folder in your Google Drive. Open share window.

![](https://i.ibb.co/F7SJkJw/image.png)

3. Share the folder with a created service account.

![](https://i.ibb.co/JpTCPK5/image.png)

4. Open the folder. Copy the last part of the URL.

![](https://i.ibb.co/F5mJRw7/image.png)

5. Paste copied value in appsettings.Development.json instead of old RootFolder value. You can also change the name of the app in the settings.

![](https://i.ibb.co/8Mws4CK/image.png)

6. Now you can use GoogleDriveService to upload/delete images in the folder.