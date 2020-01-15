To easily create a language navigation dropdown for changing the culture you can use [`LanguageNavTagHelper`][1].

Install [`LazZiya.TagHelpers`][2] from nuget:
````
Install-Package LazZiya.TagHelpers
````

Add the taghelpers to `_ViewImports.cshtml` :
````html
@addTagHelper *, LazZiya.TagHelpers
````

Add the language dropdown to `_Layout.cshtml` or any other place you want:
````html
<language-nav></language-nav>
````

For more details see [demo page][3], [github repository][4] and [article][5].

[1]:https://github.com/LazZiya/TagHelpers/blob/master/LazZiya.TagHelpers/LanguageNavTagHelper.cs
[2]:https://www.nuget.org/packages/LazZiya.TagHelpers/
[3]:http://demo.ziyad.info/en/LanguageNav
[4]:https://github.com/lazziya/taghelpers
[5]:http://www.ziyad.info/en/articles/14-Creating_Language_Dropdown_Navigation