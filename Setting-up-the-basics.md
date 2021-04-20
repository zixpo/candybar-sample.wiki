## 1. Dashboard Configurations
Open [`app/src/main/res/values/dashboard_configurations.xml`](https://github.com/zixpo/candybar-sample/blob/master/app/src/main/res/values/dashboard_configurations.xml),
there will be a lot of options to configure the dashboard. All options are documented in the XML file itself.

## 2. License Checker, Donation and Premium Request
**NOTE: IF YOU DISABLE LICENSE CHECKER, DONATION AND PREMIUM REQUEST, JUST IGNORE THIS.** 

But if you enable one of them, License Checker, Donation, Premium Request or three of them, you need to open `License.java` inside `licenses` package. 

* `private static final boolean ENABLE_LICENSE_CHECKER` &#8594; `(true)` Enable license checker. `(false)` Disable license checker.
* `private static final byte[] SALT` &#8594; Random bytes. For easy way you can go to this site [www.random.org](https://www.random.org/strings/) 

1. Set generate **20** random strings. 
2. Each string should be **2** character long. 
3. Check **numeric digit (0-9)**. 
4. Choose **each string should be unique**
5. Get string

_Here's an example_

```java
private static final byte[] SALT = new byte[] {
    66, 57, 94, 14, 05, 33, 22, 55, 10, 48, 90, 45, 40, 02, 36, 88, 76, 71, 86, 51
};
```
* `private static final String LICENSE_KEY` &#8594; You can get your license key from Google Developer Console. Open Play Developer Console. Open your app. Go to `Development tools > Services & APIs` (if you are using old Play Console) or `Monetisation setup` (if you are using new Play Console). Then you can find your license key there, it looks like `MIIBIjANBgkqhki.....`

_Here's an example_

```java
private static final String LICENSE_KEY = "MIIBIjANBgkqhki.....";
```
**NOTE:** You need to setup `SALT` and `LICENSE_KEY` if you enable **License Checker**. You need to setup only `LICENSE_KEY` if you disable **License Checker** and enable **Donation** or **Premium Request**.

* `private static final InAppBilling[] PREMIUM_REQUEST_PRODUCTS` &#8594; Premium request InApp Product Id and Premium request count.
* `private static final InAppBilling[] DONATION_PRODUCT` &#8594; Donation InApp Product Id.

**More info about InApp-Purchase can be found [here](https://github.com/zixpo/candybar-sample/wiki/Enabling-InApp-purchases).**

## 3. Icon Pack Related
Open `dashboard_icon_pack.xml` inside the values folder.

#### Icon Pack Name
* `app_name`
* `theme_title`
* `theme_name`

#### Icon Pack Creator
* `theme_author`
* `developer_name`
* `developerName`
* `authorName`

#### Icon Pack Developer Website
* `authorLink`
* `developer_link`

#### Icon Pack Description
* `theme_description`
* `theme_info`
* `theme_ad_msg`

#### Icon Pack Feature Image for Apex Launcher
* `theme_feature` &#8594; Feature image name without extension.

#### Icon Pack Previews Image
* `theme_preview1` &#8594; Preview image name without extension.
* `theme_preview2` &#8594; Preview image name without extension.
