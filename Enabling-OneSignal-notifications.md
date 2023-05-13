OneSignal can be used to send your users notifications.

### 1. Getting OneSignal App ID
* First create a OneSignal app
* Now open your app in the OneSignal dashboard
* Open settings
* Switch to `Keys & IDs` tab
* Copy your OneSignal App ID

### 2. Setting up your app
#### Setting up `build.gradle`
* Open your app's `build.gradle` (`app/build.gradle` or `build.gradle(Module : app)`)
* Remove `/*` and `*/` in line `2` and line `12`
* Fid this line at the end of the file and remove `//` (double slash)
  ````
  //implementation 'com.onesignal:OneSignal:[4.0.0, 4.99.99]'
  ````

#### Setting up `CandyBar.java`
* Open `app/src/main/java/.../applications/CandyBar.java`
* Go to line `6` and you will find `//import`, remove `//` (double slash)
* Go to line `13` and `22` and remove `/*` and `*/`
* On line 20, replace `YOUR_ONESIGNAL_APP_ID_HERE` with your OneSignal App ID
* Do Gradle sync

OneSignal notification is now enabled in your app. Go and send some notifications ;)
