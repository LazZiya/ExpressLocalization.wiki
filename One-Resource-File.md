### One resource file for each culture:
All localized strings for views, data annotations, identity errors ...etc. will take place in one resource file.
- Create empty class and name it `LocalizationResource.cs`
- Setup ExpressLocalization to use one resource file:
````cs
services.AddRazorPages
    .AddExpressLocalization<LocalizationResource>(ops => 
    {
        /* options */
    });
````
- Create one resource file for each culture `DummyClassName.Culture-Name.resx` e.g.:
  - LocalizationResource.tr.resx
  - LocalizationResource.ar.resx