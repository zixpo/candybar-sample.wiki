OneSignal can be used to see how much people are using your app. Let's Fire up OneSignal in Your App.

### 1. Getting OneSignal App ID
* First Follow [How to Create OneSignal App](https://github.com/zixpo/candybar-sample/wiki/Creating-OneSignal-App).
* Now go to your app in OneSignal Dashboard.
* Open Settings
* Switch to "Keys & IDs" Tab
* Copy Your OneSignal App ID

### 2. Setting Up in Your App
#### Setting Up `build.gradle`
* Open Your App's `build.gradle` (`app/build.gradle` or `build.gradle(Module : app)`)
* Remove `/*` and `*/` in Line `2` and in Line `12`
* Remove `/*` and `*/` in Line `41` and in Line `47`
* Go to Line `43`, You can Find Something Like this
```gradle
onesignal_app_id: 'ONESIGNAL APP ID'
```
* Replace `ONESIGNAL APP ID` with your OneSignal app ID we just retrieved
* Go to Line `84` you can find `//implementation` here, replace it with `implementation`

#### Setting Up `CandyBar.java`
* Open `app/src/main/java/.../applications/CandyBar.java`
* Go to Line `6` and replace `//import com.onesignal.OneSignal;` with `import com.onesignal.OneSignal;`
* Go to Line `13` and `24` and Remove `/*` and `*/`
* Do Gradle Sync
* Done.
