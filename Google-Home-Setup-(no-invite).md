# Google Home is now approved

These instructions are no longer necessary.

### Setup Instructions

If you have an invite to the Google Actions project, [use these instructions](https://github.com/koush/scrypted.app/wiki/Google-Home-Setup) instead.

This is a bit more involved and will require you set up a Smart Home Action project on the [Google Actions Console](https://console.actions.google.com/u/0/).
You will need to follow the instructions here, and use the following data:

* Fulfillment URL: https://home.scrypted.app/web/component/home/endpoint
* OAuth
  * Type: Auth Code
  * client id: google
  * client secret: can be anything, is currently NOT checked, and this WILL change once past certification, and the action is available to the general public. Oauth2 aud is checked on tokens to prevent any old token from being used.
  * Auth url: https://home.scrypted.app/_punch/auth
  * Token url: https://home.scrypted.app/_punch/auth/refresh

![actions_on_google](https://user-images.githubusercontent.com/73924/52752060-69f12a00-2fa6-11e9-9e60-aac0961eb6f0.png)

Once everything is set up, go to the Build button in the sidebar, and click "Test" for it to show up in your list of Google Home services.

With a project set up, you can now complete the [linking instructions](https://github.com/koush/scrypted.app/wiki/Google-Home-Setup).