## Dashboard configurations
This configuration is optional. These configurations change the behavior of the dashboard.
These include some advanced functionalities.

### What is dashboard configuration?
It provides some extra options, but it must be configured programmatically.

## How to configure it?
1. Open `CandyBar.java` inside `app/src/main/java/your/package/name/application` then you will see something like this,
```java
public class CandyBar extends CandyBarApplication {

  @NonNull
  @Override
  public Configuration onInit() {
      // Sample configuration
      Configuration configuration = new Configuration();

      configuration.setGenerateAppFilter(true);
      configuration.setGenerateAppMap(true);
      configuration.setGenerateThemeResources(true);

      return configuration;
  }
}
```
1. Currently you are using the default configuration, you can customize it based on your needs.
   These are available customization options,
- `setGenerateAppFilter(boolean)`: Generate `appfilter.xml` when building icon request
- `setGenerateAppMap(boolean)`: Generate `appmap.xml` when building icon request
- `setGenerateThemeResources(boolean)`: Generate `theme_resources.xml` when building icon request
- `setIncludeIconRequestToEmailBody(boolean)`: Include icon request text to email body
- `setNavigationIcon(NavigationIcon)`: Change navigation icon (top left)
- `setNavigationViewHeaderStyle(NavigationViewHeaderStyle)`: Change navigation drawer header style
- `setHomeGridStyle(GridStyle)`: Change home grid style, card of flat.
- `setApplyGridStyle(GridStyle)`: Change apply grid style, card of flat.
- `setWallpapersGridStyle(GridStyle)`: Change wallpapers grid style, card of flat.
- `setRequestStyle(Style)`: Change request style, card or flat.
- `setAboutStyle(Style)`: Change about style, card or flat.
- `setSocialIconColor(IconColor)`: Change icon color of social buttons that appears in `About` section.
- `setAutomaticIconsCountEnabled(boolean)`: Enable or disable automatic icons counting
- `setCustomIconsCount(int)`: Set custom number for icons count
- `setShowTabIconsCount(boolean)`: Show icons count in tab inside icons section
- `setShowTabAllIcons(boolean)`: Add tab showing all icons inside icons section
- `setTabAllIconsTitle(String)`: Set all icons tab title, default it "All Icons".
- `setCategoryForTabAllIcons(String[])`: Set which category will be included inside all icons tab, default all categories will be included.
- `setShadowEnabled(boolean)`: Enable or disable shadow
- `setShadowEnabled(ShadowOptions)`: Use options for shadow, see [here](#shadow-options) for more info.
- `setDashboardThemingEnabled(boolean)`: Enable or disable dashboard theme. If disabled users would not be able to change dashboard theme from settings.
- `setWallpaperGridPreviewQuality(int)`: Set wallpaper grid thumbnail preview quality
- `setCrashReportEnabled(boolean)`: Enable or disable crash report
- `setWallpaperJsonStructure(JsonStructure)`: Use different json structure for cloud wallpapers, read [here](./Wallpaper-JSON) for more info.
- `setColoredApplyCard(boolean)`: Enable or disable auto generated color for launchers card.
- `setOtherApps(OtherApp[])`: Show more apps inside a dialog, see [here](#show-more-apps) for more info.
- `setEmailBodyGenerator(Configuration.EmailBodyGenerator)`: Set custom generator for generating email bodies.
- `setDonationLinks(DonationLink[])`: Show donation links instead of Play Store In-App purchases.

## What is the default configuration?
By calling
```java
Configuration configuration = new Configuration();
```
It's the same as
```java
Configuration configuration = new Configuration();

configuration.setGenerateAppFilter(true);
configuration.setGenerateAppMap(false);
configuration.setGenerateThemeResources(false);
configuration.setIncludeIconRequestToEmailBody(true);
configuration.setNavigationIcon(NavigationIcon.STYLE_1);
configuration.setNavigationViewHeaderStyle(NavigationViewHeader.NORMAL);
configuration.setHomeGridStyle(GridStyle.CARD);
configuration.setApplyGridStyle(GridStyle.CARD);
configuration.setRequestStyle(Style.PORTRAIT_FLAT_LANDSCAPE_CARD);
configuration.setWallpapersGridStyle(GridStyle.CARD);
configuration.setAboutStyle(Style.PORTRAIT_FLAT_LANDSCAPE_CARD);
configuration.setSocialIconColor(IconColor.PRIMARY_TEXT);
configuration.setAutomaticIconsCountEnabled(true);
configuration.setShowTabIconsCount(false);
configuration.setShowTabAllIcons(false);
configuration.setTabAllIconsTitle("All Icons");
configuration.setShadowEnabled(true);
configuration.setDashboardThemingEnabled(true);
configuration.setWallpaperGridPreviewQuality(4);
configuration.setCrashReportEnabled(true);
configuration.setColoredApplyCard(true);
```
So if you are not going to change the default configuration, you don't need to add it.

## Still confused?
Here is a sample configuration
```java
public class CandyBar extends CandyBarApplication {

    @NonNull
    @Override
    public Configuration onInit() {
        Configuration configuration = new Configuration();

        configuration.setGenerateAppFilter(true);
        configuration.setGenerateAppMap(true);
        configuration.setGenerateThemeResources(true);

        configuration.setNavigationIcon(NavigationIcon.STYLE_4);
        configuration.setNavigationViewHeaderStyle(NavigationViewHeader.NONE);

        configuration.setHomeGridStyle(GridStyle.FLAT);
        configuration.setApplyGridStyle(GridStyle.FLAT);
        configuration.setWallpapersGridStyle(GridStyle.FLAT);
        configuration.setRequestStyle(Style.PORTRAIT_FLAT_LANDSCAPE_FLAT);
        configuration.setAboutStyle(Style.PORTRAIT_FLAT_LANDSCAPE_FLAT);

        configuration.setShowTabAllIcons(true);
        configuration.setCategoryForTabAllIcons(new String[] {
                "Games", "Apps"
        });

        return configuration;
    }
}
```

## Show More Apps
You can show more apps inside a dialog that will show when the users press more apps cards in the home section.
```java
Configuration configuration = new Configuration();
...
OtherApp[] otherApps = new OtherApp[] {
        new OtherApp(
                // You can use png file (without extension) inside drawable-nodpi folder or url
                "icon",
                "Title",
                "Description",
                "http://www.url.com"),
        new OtherApp(
                // You can use png file (without extension) inside drawable-nodpi folder or url
                "https://avatars1.githubusercontent.com/u/23138905?v=3&amp;s=300",
                "Title",
                "Description, long description. This is an example of long description.",
                "https://play.google.com/store/apps/details?id=com.material.dashboard.candybar.demo")
};
configuration.setOtherApps(otherApps);
```

## Donation Links
By default, the dashboard uses the Play Store In-App purchases for donation. But instead of this, you can also show a dialog
with links to other donation options (like links to Ko-fi, PayPal, etc.). Here's how you would do it
```java
Configuration configuration = new Configuration();
...
DonationLink[] donationLinks= new DonationLink[] {
        new DonationLink(
                // You can use png file (without extension) inside drawable-nodpi folder or url
                "icon",
                "Title",
                "Description",
                "http://www.url.com"),
        new DonationLink(
                // You can use png file (without extension) inside drawable-nodpi folder or url
                "ko_fi",
                "Ko-fi",
                "Donate me on Ko-fi",
                "https://ko-fi.com/someuser")
};
configuration.setDonationLinks(donationLinks);
```

## Shadow Options
You can use these options to disable or enable shadow.
```java
Configuration configuration = new Configuration();
...
ShadowOptions options = new ShadowOptions();
// Enable or disable toolbar shadow
options.setToolbarEnabled(true);
// Enable or disable card shadow
options.setCardEnabled(false);
// Enable or disable floating action button shadow
options.setFabEnabled(true);
// Enable or disable tap intro shadow
options.setTapIntroEnabled(true);

// Don't forget to pass it to configuration
configuration.setShadowEnabled(options);
```

## Custom email body generator
Example Java file with a custom email body generator.

`CandyBar.java`
```java
package com.candybar.sample.applications;

import androidx.annotation.NonNull;

import candybar.lib.applications.CandyBarApplication;
import candybar.lib.items.Request;

public class CandyBar extends CandyBarApplication {
    
    @NonNull
    @Override
    public Configuration onInit() {
        Configuration configuration = new Configuration();

        configuration.setEmailBodyGenerator(requests -> {
            StringBuilder emailBody = new StringBuilder();
            
            for (Request request : requests) {
                emailBody.append("Name: ").append(request.getName()).append("\n");
                emailBody.append("Package Name: ").append(request.getPackageName()).append("\n");
                emailBody.append("\n\n");
            }
            
            return emailBody.toString();
        });

        return configuration;
    }
}
```