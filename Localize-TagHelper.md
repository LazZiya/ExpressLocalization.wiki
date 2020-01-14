Localize views contents using `LocalizeTagHelper` (recommended)

Use `<localize>` tag or `localize-content` property inside any html tag to localize its contents:
````html
<localize>
    <h1>Sample title</h1>
    <p>sample contents...</p>
<localize>

<p localize-content>
    sample content...
</p>
````

Using this tag helper requires installing an additioanl nuget package [`LazZiya.TagHelpers.Localization`][4]

For more details see [repository][2] and [demo page][3].

[1]:https://github.com/LazZiya/TagHelpers.Localization#cultureanchortaghelper
[2]:https://github.com/LazZiya/TagHelpers.Localization
[3]:http://demo.ziyad.info/en/localize
[4]:https://www.nuget.org/packages/LazZiya.TagHelpers.Localization/