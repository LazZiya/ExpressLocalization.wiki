**ExpressLocalization** supports shared resources, it is possible to use one resource file for each culture, or multiple resources. See `ExpressLocalization Methods` for more details.

First we need to create a folder to keep all resource files in one place. So create a new folder in the project root and name it _LocalizationResources_, we will create all our dummy classes and resource files under this folder.

> Notices : 
> - In order for **ExpessLocalization** to access the shared resource files a dummy class must be created for each resource type.
> - The folder can be in the project root or in a shared class library project as well
> - You are free to use your own naming for the dummy classes and resource files.

## Setup method
You are free to choose how many resource files will be used to handle localized strings for each culture.
- [A - One resource file for each culture](#a---one-resource-file-for-each-culture)
- [B - Two resource files for each culture](#b---two-resource-files-for-each-culture)
- [C - Four resource files for each culture](#c---four-resource-files-for-each-culture)

### A - One resource file for each culture:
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
- Create resource file for each culture and let the filename be like `{dummy class name}.{culture name}` e.g.:
  - LocalizationResource.tr.resx
  - LocalizationResource.ar.resx

### B - Two resource files for each culture:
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

### C - Four resource files for each culture:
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