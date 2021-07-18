OneSignal can be used to send your users notifications.

### 1. Getting OneSignal App ID
* First create an OneSignal app
* Now open your app in OneSignal dashboard
* Open settings
* Switch to `Keys & IDs` tab
* Copy your OneSignal app ID

### 2. Setting Up in Your App
#### Setting Up `build.gradle`
* Open Your App's `build.gradle` (`app/build.gradle` or `build.gradle(Module : app)`)
* Remove `/*` and `*/` in line `2` and in line `12`
* Remove `/*` and `*/` in line `31` and in line `35`
* Go to Line `32`, You can find something like this
```gradle
onesignal_app_id: "ONESIGNAL APP ID"
```
* Replace `ONESIGNAL APP ID` with your OneSignal app ID we just retrieved
* Go to line `79` you can find `//implementation`, replace it with `implementation`

#### Setting Up `CandyBar.java`
* Open `app/src/main/java/.../applications/CandyBar.java`
* Go to Line `6` and replace `//import com.onesignal.OneSignal;` with `import com.onesignal.OneSignal;`
* Go to Line `13` and `24` and Remove `/*` and `*/`
* Do Gradle Sync
* Done.
