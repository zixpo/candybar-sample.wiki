It's recommended that you set up the new dashboard.

After you've done setting up the new dashboard, you can continue with this guide.

### Copying icons and appfilter.xml from old dashboard
Just copy these folders from the old dashboard to new dashboard
- `app/src/main/res/drawable-*`
- `app/src/main/res/mipmap-*`
- `app/src/main/res/xml`

Also copy your `appfilter.xml` and `drawable.xml` to `app/src/main/assets`

### Migrating to the new wallpaper JSON structure
The change is pretty simple.

Suppose this is the JSON in old format
```json
{
  "Wallpapers": [
    {
      "name": "Toyota Rock Car",
      "author": "JC Falcon",
      "url": "https://images.unsplash.com/photo-1564844159766-f1565806300b?ixlib=rb-1.2.1&q=80",
      "thumbUrl": "https://images.unsplash.com/photo-1564844159766-f1565806300b?ixlib=rb-1.2.1&q=80&w=200"
    },
    {
      "name": "Tasty Fruit",
      "author": "Alexandra Kikot",
      "url": "https://images.unsplash.com/photo-1564750497011-ead0ce4b9448?ixlib=rb-1.2.1&q=80",
      "thumbUrl": "https://images.unsplash.com/photo-1564750497011-ead0ce4b9448?ixlib=rb-1.2.1&q=80&w=200"
    }
  ]
}
```

then our new JSON would look like this
```json
[
  {
    "name": "Toyota Rock Car",
    "author": "JC Falcon",
    "url": "https://images.unsplash.com/photo-1564844159766-f1565806300b?ixlib=rb-1.2.1&q=80",
    "thumbUrl": "https://images.unsplash.com/photo-1564844159766-f1565806300b?ixlib=rb-1.2.1&q=80&w=200"
  },
  {
    "name": "Tasty Fruit",
    "author": "Alexandra Kikot",
    "url": "https://images.unsplash.com/photo-1564750497011-ead0ce4b9448?ixlib=rb-1.2.1&q=80",
    "thumbUrl": "https://images.unsplash.com/photo-1564750497011-ead0ce4b9448?ixlib=rb-1.2.1&q=80&w=200"
  }
]
```

These are the changes
```diff
- {
-   "Wallpapers": [
+ [
    {
      "name": "Toyota Rock Car",
      "author": "JC Falcon",
      "url": "https://images.unsplash.com/photo-1564844159766-f1565806300b?ixlib=rb-1.2.1&q=80",
      "thumbUrl": "https://images.unsplash.com/photo-1564844159766-f1565806300b?ixlib=rb-1.2.1&q=80&w=200"
    },
    {
      "name": "Tasty Fruit",
      "author": "Alexandra Kikot",
      "url": "https://images.unsplash.com/photo-1564750497011-ead0ce4b9448?ixlib=rb-1.2.1&q=80",
      "thumbUrl": "https://images.unsplash.com/photo-1564750497011-ead0ce4b9448?ixlib=rb-1.2.1&q=80&w=200"
    }
  ]
- }
```

Now you're good to go with the new CandyBar.
