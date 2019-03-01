## Setup

1. Install the [VSCode Duktape Debugger extension](https://marketplace.visualstudio.com/items?itemName=koush.duk-debug)
1. Open Scrypted's web console, go to the Plugin component, and create a new Script.
2. Set the type to Device. Select/check the OnOff interface. Save.
2. Click the Debug button. This sets the script as the deployment and debug target for VS Code.
2. Download or Git clone the [sample](https://github.com/koush/scrypted-vscode) and open it in VS Code.
3. In the sample's directory, run: npm install
3. Set the IP of your Android in your [settings.json](https://github.com/koush/scrypted-vscode/blob/master/.vscode/settings.json).
4. Set some breakpoints, and press the Launch (Scrypted Debugger) button.
5. In the Scrypted Management Console, turn the virtual light on and off. The breakpoints you set will be hit.

![main_js_ _scrypted-lifx](https://user-images.githubusercontent.com/73924/52758610-cdd31d00-2fbd-11e9-8ab1-a83925172d0d.png)

## Examples
The aforementioned repository is just a starter project that prints some stuff to the log. There are many [full samples](https://github.com/koush/scrypted.app/wiki/Integrations#devices) available as well.