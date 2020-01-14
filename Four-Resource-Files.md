### Four resource files for each culture:
If you still want to split error messages to different resource files, you can create a resource file for each type as below:
- Create a dummy class for views localization `ViewLocalizationResource.cs`
- Create a dummy class for data annotations errors localization `DataAnnotationsLocalizationResource.cs`
- Create a dummy class for model binding errors localization `ModelBindingLocalizationResource.cs`
- Create a dummy class for identity errors localization `IdentityErrorsLocalizationResource.cs`
- Setup ExpressLocalization to use two resource files:
````cs
services.AddRazorPages
    .AddExpressLocalization<ViewLocalizationResource, DataAnnotationsLocalizationResource, ModelBindingLocalizationResource, IdentityErrorsLocalizationResource>(ops => 
    {
        /* options */
    });
````
- Create four resource files for each culture and let the filename be like `{dummy class name}.{culture name}` e.g.:
  - Turkish culture:
    - ViewLocalizationResource.tr.resx
    - DataAnnotationsLocalizationResource.tr.resx
    - ModelBindingLocalizationResource.tr.resx
    - IdentityErrorsLocalizationResource.tr.resx
  - Arabic culture:
    - ViewLocalizationResource.ar.resx
    - DataAnnotationsLocalizationResource.ar.resx
    - ModelBindingLocalizationResource.ar.resx
    - IdentityErrorsLocalizationResource.ar.resx