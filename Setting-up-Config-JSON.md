## What is Config JSON
Config JSON contains few data which is used by CandyBar Dashboard. You have to store the JSON in cloud.

There are two parts of Config JSON. Parts are - App Updater and Disable Request.

### App Updater
First Enable Check for Update Button.
- Open `dashboard_configuration.xml`.
- Enable Check for update button by finding line like this and setting it's value to true.
```xml
<bool name="enable_check_update">true</bool>
```

The Link will be Used for Checking your app for Updates. The JSON which will be used for AppUpdater will Look Like this -

The Bare Minimum JSON Items for App Updater -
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

Remember to Update your Config JSON's `latestVersionCode` with your `versionCode` when Updating your app.

### Disable Request
You can even Disable Icon Request from Config JSON. Sometime You update your app and many people use old version and they do icon request. It's possible that you already completed those icons but again requested because of using old version. To Prevent this Disable Request from Config JSON was made. Let's See How to Set this up.

First Enable Check for JSON Before Requesting Icons
- Open `dashboard_configuration.xml`.
- Find this line and set it to true -
```xml
<bool name="json_check_before_request">true</bool>
```

In Config JSON these are bare minimum items for Disable Request -

```json
{
  "url": "https://github.com/zixpo/candybar",
  "disableRequest": {
    "below": 10,
    "on": "40 20 353"
  }
}
```

In Above JSON -
- `url` is a string of url which will be opened when users tap 'Update' Button.
- `disableRequest` is a JSON Object which contains two items
  - `below` is a number. It defines from which `versionCode` the Request will be blocked.
  - `on` is string of `versionCode`s in which the Icon Request will be blocked. Separate the Version Codes using space ` ` or comma `,`, Like if you want to disable icon request in app with version codes 10, 23, 75 you will set `on`'s value to either `10,23,75` or `10 23 75`.

### Combining JSON or Using Both JSON
You can use both features, just combine those JSONs, Like this -
```json
{
  "latestVersion": "1.1",
  "latestVersionCode": 1,
  "disableRequest": {
    "below": 10,
    "on": "40 20 353"
  },
  "url": "https://github.com/zixpo/candybar",
  "releaseNotes": [
    "This is the text which will be shown on Update",
    "Another Release Note"
    "You can Use <b>Text</b> <i>Formatting</i> <u>Too</u>"
  ]
}
```

Pretty Easy, Right.

Now save this JSON and upload it to any hosting service like GitHub etc. Then Retrieve the Raw link of the JSON File and Add it `dashboard_configuration.xml`. To Do that -

- Open `dashboard_configuration.xml`
- Find this line
```xml
<string name="config_json"></string>
```
and set it value to JSON's link
```xml
<string name="config_json">https://yourwebsite.com/link/to/config.json</string>
```

Now Check Update and Disable Request will work on Your App :)
