## Requirements
Latest version of
- Android Studio
- Android SDK Build Tools
- SDK Platform

The last two will automatically get installed, so you need to only install Android Studio.

### 1. Download sample project
First, download the sample project. [Click here to download the ZIP](https://github.com/zixpo/candybar-sample/archive/main.zip), save it.

### 2. Import Project to Android Studio
- Find the file that you have just downloaded.
  Extract it (You can find something like `Extract Here` if you're using WinZIP or WinRAR).
  Rename the folder to whatever you want (like your icon pack's name). This folder is our project folder.
- Open Android Studio. Choose `Open`. Locate and choose your project folder.

Let the Gradle sync for the first time. Wait until it finishes.

### 3. Changing package name
- If you're using Android View open the following directory `app/java`. If you're using Project View open `app/src/main/java`.
- Right-click on it. Choose `New > Package`
- Enter package name, and this will be our app's package name. Ex. `com.yourname.appname`.
- Select `activities`, `applications`, `licenses` and `services` packages. Cut them (Ctrl+X). Paste them into your newly created package.
  Delete the blank package.

### 4. Changing package name in other places
- In Android Studio go to `Edit > Find > Replace in Files`
- In the first text input box write `com.candybar.sample` and in the second input box write your app's package name
- Choose `In Project`
- Click `Replace All`
- Do Gradle Sync
