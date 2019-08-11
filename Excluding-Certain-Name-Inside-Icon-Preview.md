Open `dashboard_icon_name_replacer.xml` inside values folder.
* `enable_icon_name_replacer` &#8594; `(true)` Enable icon name replacer. `(false)` Disable icon name replacer.
* `icon_name_replacer` &#8594; Put specific word that you want to repalce.

_Here an example_

You want to remove word `app_` or replace word `app_` with `(blank)`.
```xml
<string-array name="icon_name_replacer">
    <!-- Word "app_" will be replaced with "" -->
    <item>app_,</item>
</string-array>
```

**Format:** Word that you want to repalce + ,(comma) + Word that you want to replace with
