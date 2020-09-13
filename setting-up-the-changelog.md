Open `app/src/main/res/values/changelog.xml`. In CandyBar changelog supports HTML formatting.

- `changelog_date`: Version date, will be shown below version number in changelog dialog.
  If you don't want to show date, just set `changelog_date` to empty (ex: `<string name="changelog_date"></string>`).
- `changelog`: Your changelog. Supports HTML formatting.
<br>`<b>Text</b>` -> **Bold text**
<br>`<i>Text</i>` -> _Italic text_
<br>`<u>Text</u>` -> <u>Underline text</u>
<br>`<a href="linkUrl">Link Text</a>` -> [Link Text](linkUrl)
