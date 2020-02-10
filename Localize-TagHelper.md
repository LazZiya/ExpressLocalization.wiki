Localize views using `LocalizeTagHelper`, first it must be added to `_ViewImports.cshtml_
````razor
@addTagHelper *, LazZiya.ExpressLocalization
````

> `LocalizeTagHelper` is included in `LazZiya.ExpressLocalization` starting from v4.0, for earlier versions it must be installed separately. See the bottom of this page for instructions.


Use `<localize>` tag or `localize-content` property inside any html tag to localize its contents
````html
<localize>
    <h1>Sample title</h1>
    <p>sample contents...</p>
<localize>
````
Localize any html tag with `localize-content` attribute
````html
<p localize-content>
    sample content...
</p>
````
Localize attributes using `localize-att-*`
````html
<img src="/images/picture.jpg" localize-att-title="Picture title"/>
````

Force specific culture regardless the request culture
````html
<p localize-culture="tr">
    This content will always be localized with TR culture
</p>
````

Localize a text with arguments using `localize-args`
````html
@{
    var args = new[] { "http://demo.ziyad.info", 8 }
}

<p localize-args="@args">
    Visit {0} to see a total of {1} demos
</p>
````

Specify localization resource using `localize-source`
````html
<p localize-source="typeof(SharedResourceType)">
    This content will be localized from a specific shared resource.
</p>
````

Starting from v4.0 `localize` tag helper is included in `LazZiya.ExpressLocalization`.
For versions earlier than v4.0 it requires installing an additional nuget package [`LazZiya.TagHelpers.Localization`][4].

For more details see [repository][2] and [demo page][3].

[1]:https://github.com/LazZiya/TagHelpers.Localization#cultureanchortaghelper
[2]:https://github.com/LazZiya/TagHelpers.Localization
[3]:http://demo.ziyad.info/en/localize
[4]:https://www.nuget.org/packages/LazZiya.TagHelpers.Localization/