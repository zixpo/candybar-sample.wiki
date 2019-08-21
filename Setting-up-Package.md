## Requirements
* Latest Version of Android Studio
* Android SDK Build Tools 29
* API 28 SDK Platform
* Latest version of Android Support Library
* Java SE Development Kit 8

### 1. Download Sample Project
First Download The Sample Project. Go [Here](https://github.com/zixpo/candybar-sample/archive/master.zip), save it.

### 2. Import Project to Android Studio
* Find the File that you have just downloaded. Extract it (You can find Something like "Extract Here" if you're using WinZIP or WinRAR). Rename the Folder with whatever you want. This Folder is Our Project Folder.
* Open Android Studio. Choose `Open Existing Android Studio Project`. Choose Your Project Folder.

Let the Gradle Sync for the First Time. Wait until it Finishes.

### 3. Changing Package Name

* If you're using Android View Open Following Directory `app/java`. If you're using Project View Open `app/src/main/java`.
* Right Click on it. Choose `New > Package`
* Enter Package name, and This will be our app's Package Name. Ex. `com.yourname.appname`.

* Select activities, applications, licenses, services packages. Cut them (Ctrl+x). Paste them to your newly created package. Delete Blank Package.

### 4. Changing Package Name in Other Places
* In Android Studio go to `Edit > Find > Replace in Path`
* In First Text input box write `com.candybar.sample` and in Second input box write your app's package name
* Choose `In Project`
* Click `Replace All`
* Do Gradle Sync.
