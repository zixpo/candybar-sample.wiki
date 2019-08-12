This configuration is optional, they can even change dashboard's behavior.

## What is dashboard configuration?
Basically it provides some options, but it must be configured programmatically. Dashboard configuration only available in release [3.2.0](https://github.com/danimahardhika/candybar-library/releases/tag/3.2.0) and above.

## How to configure it?
1. Open `CandyBar.java` inside `apps\java\com.yourpackagename\applications\` then you will see something like this,
```java
public class CandyBar extends CandyBarApplication {

    @Override
    public void onCreate() {
        initApplication();
    }
}
```
2. Declare the configuration class and pass it to `initApplication()`
```java
public class CandyBar extends CandyBarApplication {

    @Override
    public void onCreate() {
        Configuration configuration = new Configuration();
        initApplication(configuration);
    }
}
```
3. At the moment you are using default generated configuration, you can customize it based on your needs. These are available customization,
* `setGenerateAppFilter(boolean)` &#8594; Generate `appfilter.xml` when building icon request
* `setGenerateAppMap(boolean)` &#8594; Generate `appmap.xml` when building icon request
* `setGenerateThemeResources(boolean)` &#8594; Generate `theme_resources.xml` when building icon request
* `setIncludeIconRequestToEmailBody(boolean)` &#8594; Include icon request text to email body
* `setNavigationIcon(NavigationIcon)` &#8594; Change navigation icon (top left)
* `setNavigationViewHeaderStyle(NavigationViewHeaderStyle)` &#8594; Change navigation drawer header style
* `setHomeGridStyle(GridStyle)` &#8594; Change home grid style, card of flat.
* `setApplyGridStyle(GridStyle)` &#8594; Change apply grid style, card of flat.
* `setWallpapersGridStyle(GridStyle)` &#8594; Change wallpapers grid style, card of flat.
* `setRequestStyle(Style)` &#8594; Change request style, card or flat.
* `setAboutStyle(Style)` &#8594; Change about style, card or flat.
* `setSocialIconColor(IconColor)` &#8594; Change icon color of iconized social buttons
* `setAutomaticIconsCountEnabled(boolean)` &#8594; Enable or disable automatic icons counting
* `setCustomIconsCount(int)` &#8594; Set custom number for icons count
* `setShowTabIconsCount(boolean)` &#8594; Show icons count in tab inside icons section
* `setShowTabAllIcons(boolean)` &#8594; Add tab showing all icons inside icons section
* `setTabAllIconsTitle(String)` &#8594; Set all icons tab title, default it "All Icons".
* `setCategoryForTabAllIcons(String[])` &#8594; Set which category will be included inside all icons tab, default all categories will be included.
* `setShadowEnabled(boolean)` &#8594; Enable or disable shadow
* `setShadowEnabled(ShadowOptions)` &#8594; Use options for shadow, see [here](https://github.com/danimahardhika/candybar-library/wiki/Dashboard-Configuration#shadow-options) for more info.
* `setDashboardThemingEnabled(boolean)` &#8594; Enable or disable dashboard theme, if disabled user not be able to change dashboard theme from settings.
* `setWallpaperGridPreviewQuality(int)` &#8594; Set wallpaper grid thumbnail preview quality
* `setCrashReportEnabled(boolean)` &#8594; Enable or disable crash report
* `setWallpaperJsonStructure(JsonStructure)` &#8594; Use different json structure for cloud wallpapers, read [here](https://github.com/danimahardhika/candybar-library/wiki/Wallpaper-Json-Structure) for more info.
* `setColoredApplyCard(boolean)` &#8594; Enable or disable auto generated color for launchers card.
* `setOtherApps(OtherApp[])` &#8594; Show more apps inside a dialog, see [here](https://github.com/danimahardhika/candybar-library/wiki/Dashboard-Configuration#show-more-apps) for more info.

## What is default configuration?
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
Here a sample configuration
```java
public class CandyBar extends CandyBarApplication {

    @Override
    public void onCreate() {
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

        initApplication(configuration);
    }
}
```

## Show More Apps
With release [3.3.0](https://github.com/danimahardhika/candybar-library/releases/tag/3.3.0) you can show more apps inside a dialog that will shown when user press more apps card in home section.
```java
Configuration configuration = new Configuration();
...
 OtherApp[] otherApps = new OtherApp[] {
        new OtherApp(
                //You can use png file (without extension) inside drawable-nodpi folder or url
                "icon",
                "Title",
                "Description",
                "http://www.url.com"),
        new OtherApp(
                //You can use png file (without extension) inside drawable-nodpi folder or url
                "https://avatars1.githubusercontent.com/u/23138905?v=3&amp;s=300",
                "Title",
                "Description, long description. This is an example of long description.",
                "https://play.google.com/store/apps/details?id=com.material.dashboard.candybar.demo")
};
configuration.setOtherApps(otherApps);
```

## Shadow Options
With release [3.3.2](https://github.com/danimahardhika/candybar-library/releases/tag/3.3.2) you can use options to disable or enable shadow.
```java
Configuration configuration = new Configuration();
...
ShadowOptions options = new ShadowOptions();
//Enable or disable toolbar shadow
options.setToolbarEnabled(true);
//Enable or disable card shadow
options.setCardEnabled(false);
//Enable or disable floating action button shadow
options.setFabEnabled(true);
//Enable or disable tap intro shadow
options.setTapIntroEnabled(true);

//Don't forget to pass it to configuration
configuration.setShadowEnabled(options);
```
