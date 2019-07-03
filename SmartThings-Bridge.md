# Setup for Basic Control
* [Install the SmartThings plugin](https://home.scrypted.app/web/component/script/install) in the Scrypted web console
* Follow the notification within Scrypted to get a SmartThings personal access token and provide it.

# Events and Device state
This requires a SmartApp to be installed.
1. Open the [SmartApps console in SmartThings](https://graph.api.smartthings.com/ide/apps)
2. Add the repository (see screenshot and copy paste from below) ![smartapps](https://user-images.githubusercontent.com/73924/52896047-47623b00-3177-11e9-8481-b5dd22706f7b.png)
  * Owner: koush
  * Name: scrypted-smartthings
  * Branch: master
3. Click Update from Repo and install scrypted-smartthings
4. Click the Scrypted SmartApp
  * App Settings - Enable Oauth
  * Save
  * Publish
5. In SmartThings mobile app, install the newly imported SmartApp:
  * Automations Tab
  * My Apps
  * Scrypted Bridge