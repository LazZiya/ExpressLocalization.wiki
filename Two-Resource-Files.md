### Two resource files for each culture:
Some localized resources are fixed for all projects (e.g.: Data annotations errors, identity errors, model binding errors). So, it can be useful to have separate resource file for these framework messages, and another resource file for views.
- Create empty class for framework messages under _LocalizationResources_ folder and name it: `ExpressLocalizationResource.cs`
- Create empty class for views localization under _LocalizationResources_ folder and name it: `ViewLocalizationResource.cs`
- Setup ExpressLocalization to use two resource files:
````cs
services.AddRazorPages
    .AddExpressLocalization<ExpressLocalizationResource, ViewLocalizationResource>(ops => 
    {
        /* options */
    });
````
- Create two resource files for each culture and let the filename be like `{dummy class name}.{culture name}` e.g.:
  - Turkish culture:
    - ExpressLocalizationResource.tr.resx
    - ViewLocalizationResource.tr.resx
  - Arabic culture:
    - ExpressLocalizationResource.ar.resx
    - ViewLocalizationResource.ar.resx