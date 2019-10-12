## 1. Icon Pack Related
Open `dashboard_icon_pack.xml` inside values folder.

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

## 2. Dashboard Configurations
Open `dashboard_configurations.xml` inside values folder, there will be a lot of options to configure the dashboard.

#### Theme
* `use_dark_theme` &#8594; `(true)` Use dark theme as default theme. `(false)` Use light theme as default theme.

#### Muzei Live Wallpaper
* `muzei_art_source_name` &#8594; Muzei Live Wallpaper art source name.
* `muzei_art_source_desc` &#8594; Muzei Live Wallpaper art source description.
* `muzei_color` &#8594; Muzei Live Wallpaper art source color.

#### Home
* `home_title` &#8594; Text below home image
* `home_image` &#8594; Home image, you can use drawable or image url for home image. If you don't want to show image just set to empty `<string name="home_image"></string>`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5UlpSb0pkQ0VsRFE" width="400" align="middle"></p>
<p align="center">Home image should have 16:9 aspect ratio</p>

* `home_description` &#8594; Description below home image. If you don't want to show description just set this to empty `<string name="home_description"></string>`.
* `google_play_dev` &#8594; Link to google play store developer. If you don't want to show this just set to empty `<string name="google_play_dev"></string>`.
* `use_flat_card` &#8594; `(false)` To use new flat styled card set it to `(true)`.

#### Home Buttons
* `rate_and_review_link` &#8594; The link which will open when you press "Rate and Review" Button.
* `share_link` &#8594; The Link which will be used when you Share your app.
* `enable_check_update` &#8594; `(true)` Enable `Check for Update` Button in Home. It Showed after the Share Icon. You've to Also Provide `config_json` for that. [Learn More](https://github.com/zixpo/candybar-sample/wiki/Setting-up-Config-JSON). `(false)` to Disable this.

#### Navigation Drawer
* `navigation_view_header` &#8594; Navigation drawer header image, you can use drawable or image url. If you don't want to show image just set to empty `<string name="navigation_view_header"></string>`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5MVRUQUxkNFk4N0U" width="400" align="middle"/></p>
<p align="center">Navigation view header should have 4:3 aspect ratio</p>

* `navigation_view_header_title` &#8594; Text on navigation drawer header. If you don't want to show text just set to empty `<string name="navigation_view_header_title"></string>`.

#### Icon Request

**NOTE:** Icon request reads `appfilter.xml` from `xml` folder.

* `enable_icon_request` &#8594; `(true)` Enable regular icon request. `(false)` Disable regular icon request.
* `enable_icon_request_limit` &#8594; `(true)` Enable regular icon request limit. `(false)` Disable regular icon request limit.
* `icon_request_limit` &#8594; Regular icon request limit count. Example if you set `icon_request_limit = 10`, user only able to make 10 request in all time. If regular icon request limit is disabled `(enable_icon_request_limit = false)`, just ignore this.
* `reset_icon_request_limit` &#8594; Regular icon request used count will be reset to 0 after the update. User only able to make specific number of request on each icon pack version. If regular icon request limit is disabled `(enable_icon_request_limit = false)`, just ignore this.
* `json_check_before_request` &#8594; `(true)` Checks JSON Provided in `config_json` Before Requesting Icons. You can Even Disable Requests from the JSON. [Learn More](https://github.com/zixpo/candybar-sample/wiki/Setting-up-Config-JSON). `(false)` Will not check Before Requesting Icon.
* `enable_premium_request` &#8594; `(true)` Enable premium icon request, pay to request. `(false)` Disable premium icon request. [See this also](https://github.com/zixpo/candybar-sample/wiki/Enabling-InApp-Purchases#Enabling-Premium-Request)
* `enable_non_mail_app_request` &#8594; `(true)` Your user can Request Icons Even Using Non-Mailing App. `(false)` User can Only Request Using Mailing App.
* `dev_email` &#8594; Email address that will be used to send icon request.
* `request_email_subject` &#8594; Text which will be used as Regular Icon Request's Email Subject. Leave Empty to Use Default One.
* `premium_request_email_subject` &#8594; Text which will be used as Premium Icon Request's Email Subject. Leave Empty to Use Default One.

#### Cloud Wallpapers
* `wallpaper_json` &#8594; Wallpaper JSON link. You can see JSON Example [Here](https://github.com/zixpo/candybar-sources/blob/master/wallpapers.json). Already have different JSON? Read [Here](https://github.com/zixpo/candybar-sample/wiki/Wallpaper-JSON) to use different JSON structure. If your Icon Pack doesn't contains any wallpaper, just set to empty `<string name="wallpaper_json"></string>`. Wallpapers section in navigation drawer will not visible.

**NOTE:** Your wallpaper format **MUST** be `*.jpeg` or `*.jpg`.

* `enable_wallpaper_download` &#8594; `(true)` User able to download wallpaper. `(false)` User not able to download wallpaper, but user still able to apply wallpaper from dashboard.
* `card_wallpaper_auto_generated_color` &#8594; `(true)` Wallpaper card background color will be generated automatically based on wallpaper vibrant color. `(false)` Wallpaper card background will remain white or dark grey depends on theme used, light or dark.
* `wallpaper_show_name_author` &#8594; `(true)` Show name and author below wallpaper. `(false)` Hide name and author below wallpaper.

#### About
* `about_image` &#8594; About header image, you can use drawable or image url for about header image. If you don't want to show image just set to empty `<string name="about_image"></string>`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5ZXhqMHh4X1hROFE" width="400" align="middle"/></p>
<p align="center">About image should have 16:7 aspect ratio</p>

* `about_profile_image` &#8594; Profile image on about header, you can use drawable or image url for profile image.
* `about_title` &#8594; Text below `about_profile_image`.
* `about_desc` &#8594; Text below `about_title`.
* `about_social_links` &#8594; Social link inside about, supported url Email, Behance, Dribbble, Facebook, Github, Google+, Instagram, Pinterest, Twitter. The link will be marked as regular website if doesn't listed.

_Here an example_

```xml
<string-array name="about_social_links">
    <item>https://www.instagram.com/_u/yourusername</item>
    <item>https://twitter.com/</item>
    <item>https://www.behance.net/</item>
    <item>https://plus.google.com/u/1/+yourusername</item>
    <item>http://github.com/yourusername</item>
    <item>http://www.yourwebsite.com</item>
    <item>your@email.com</item>
</string-array>
```

* `show_contributors_dialog` &#8594; Show contributors dialog inside about section. Take a look inside `values/xml/contributors.xml` to add contributors.
* `privacy_policy_link` &#8594; Link to your Privacy Policy. Your User can see this in About Section. Set Blank to Disable.
* `terms_and_conditions_link` &#8594; Link to your Terms and Conditions. Your User can see this in About Section. Set Blank to Disable.

#### Donation
* `enable_donation` &#8594; `(true)` Enable and show donation in navigation drawer. `(false)` Disable and hide donation in navigation drawer. [See this also](https://github.com/zixpo/candybar-sample/wiki/Enabling-InApp-Purchases#Enabling-Donations)

#### Playstore Check
* `playstore_check_enabled` &#8594; `(true)` Checks if your App instaleed from Playstore or not. If Installed from Outside of Playstore it will close the app. `(false)` to Disable this.

#### Intro Guides
* `show_intro` &#8594; `(true)` Shows guide about how to use your app when user opens your app for first time. `(false)` Disable Showing Intro Guides.

#### Icons
* `show_icon_name` &#8594; `(true)` Show icon name below icon. `(false)` Hide icon name below icon.
* `enable_icons_sort` &#8594; `(true)` Dashboard will sort icon list from `drawable.xml` alphabetically. `(false)` Dashboard will leave icon list from `drawable.xml` as it is. By disabling this, icons section will load faster. You can use [CandyBar Icons Builder](https://github.com/danimahardhika/candybar-library/wiki/CandyBar-Tools#1-icons-builder) to generate `drawable.xml` that already sorted.

#### Using Config JSON
See [this](https://github.com/zixpo/candybar-sample/wiki/Setting-up-Config-JSON). It is Optional.

#### Splash Screen Text
Copy and paste this
```xml
<string name="splash_screen_title">CandyBar Material Dashboard</string>
```
to `dashboard_configurations.xml`. Replace "CandyBar Material Dashboard" with your own text.

_Here an example_

```xml
<string name="splash_screen_title">My Own Text</string>
```

If you don't want to show it, just set to empty.
```xml
<string name="splash_screen_title"></string>
```
