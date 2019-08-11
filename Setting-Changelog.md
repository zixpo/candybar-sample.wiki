Open `changelog.xml` inside values folder, changelog support html formatting.

* `changelog_date` &#8594; Version date, will be shown below version number in changelog dialog. If you don't want to show date, just set `changelog_date` to empty `<string name="changelog_date"></string>`.
* `changelog` &#8594; Your changelog. Support html formatting.
<br>`<b>Text</b>` &#8594; **Bold text**
<br>`<i>Text</i>` &#8594; _Italic text_
<br>`<u>Text</u>` &#8594; <u>Underline text</u>
<br>`<a href="linkUrl">Link Text</a>` &#8594; [Link Text](linkUrl)
