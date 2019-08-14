### From v3.5.0-b5 to v3.5.0-b6
#### 1. Change CandyBar Version in `build.gradle`
* Go to `app/build.gradle` or `build.gradle(Module : app)`
* Find this line
```gradle
implementation 'com.github.zixpo:candybar:v3.5.0-b5'
```
* Change `v3.5.0-b5` to `v3.5.0-b6`
* Do Gradle Sync.

#### Configuration Changes
* Go to `dashboard_configuration.xml`
* There are New Configs, You've to add them manually. All configs are inside of `<resources></resources>`, So you've to add these new Configurations inside of this.
* Go to line before `</resources>` and add these lines (Simply Copy and Paste them)
```xml
<!-- If you set it to true, your user can even choose non-mailing app for requesting Icons -->
<bool name="enable_non_mail_app_request">false</bool>

<!-- CandyBar Config JSON Link -->
<string name="config_json_link"></string>

<!-- Closes app if installed outside of Playstore -->
<bool name="playstore_check_enabled">false</bool>

<!-- Enable Check for Update -->
<bool name="enable_check_update">true</bool>

<!-- Enable JSON Data check before Requesting Icons -->
<bool name="json_check_before_request">true</bool>
```
* Remove this line (Because CandyBar Now Checks for Update from `candybar_config_json`)
```xml
<string name="update_json_link"></string>
```