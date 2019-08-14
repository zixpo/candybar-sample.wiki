## AppUpdater
You will make a JSON with few Informations Like Latest App Version. AppUpdater will compare your installed app's version with the latest app version declared in JSON. If it finds your app's version lower than the version Provided in JSON then it will show your user that app update is available. Let's Configure it.

Open `dashboard_configuration.xml`.

You can find line like this `<string name="update_json_link"></string>`. Add link to Your Appcs JSON's Link. Something like this
```xml
<string name="update_json_link">https://your.website.com/link/to/updater.json</string>
```

If you don't want it Leave it Empty, You can Go back if you left it empty.

The Link will be Used for Checking your app for Updates. The JSON which will be used for AppUpdater will Look Like this -
```json
{
  "latestVersion": "1.1",
  "latestVersionCode": 1,
  "url": "https://github.com/zixpo/candybar",
  "releaseNotes": [
    "This is the text which will be shown on Update",
    "Another Release Note"
    "You can Use <b>Text</b> <i>Formatting</i> <u>Too</u>"
  ]
}
```
In this above JSON -
* `latestVersion` is the Name of Your Latest Version like `versionName` of your App's `build.gradle`.
* `latestVersionCode` is latestVersionCode which is available for your app, it's like `versionCode` of `build.gradle`.
* `url` is the url which will be opened when your users tap 'Update' Button.
* `releaseNotes` will be shown like changelog about What's New in the update.

Remember to Update your AppUpdater's JSON's `latestVersionCode` with your `versionCode` when Updating.
