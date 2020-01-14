## What is ExpressLocalization? 

A nuget package to simplify the localization of any Asp.Net Core web app to one step only. All below localization settings in one clean step:

- Global route template: Add {culture} paramter to all routes, so urls will be like http://www.example.com/en-US/
- RouteValueRequestCultureProvider : Register route value request culture provider, so culture selection will be based on route value
- ViewLocalization : Use [LocalizeTagHelper](https://github.com/lazziya/TagHelpers.Localization) for localizing all razor pages depending on a shared resource. In order to use LocalizetagHelper [LazZiya.TagHelpers.Localization](https://github.com/lazziya/TagHelpers.Localization) must be installed separately.
- DataAnnotations Localization : All data annotations validation messages and display names attributes localization
- ModelBinding Localization : localize model binding error messages
- IdentityErrors Localization : localize identity describer error messages
- Client Side Validation : include all client side libraries for validating localized input fields like decimal numbers. This option requires [LazZiya.TagHelpers](http://github.com/lazziya/TagHelpers) package that will be installed automatically.
