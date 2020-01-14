**ExpressLocalization** supports shared resources, it is possible to use one resource file for each culture, or multiple resources. See `ExpressLocalization Methods` for more details.

For easy management of resource files, it is recommended to create a folder in the project root or in a shared class library project to handle all resources in it. 

So, first create a folder and name it **LocalizationResources**

If you are going to use one resource file, all strings in views, data annotations, properties display names, identity errors ...etc. will take place in this one file.

One resource file for each culture:
- Use below method:
````cs
public static IMvcBuilder AddExpressLocalization<TLocalizationResource>(this IMvcBuilder builder, Action<ExpressLocalizationOptions> options) where TLocalizationResource : class;
````

- Create empty class inside "LocalizationResources" folder and name it: `ExressLocalizationResource.cs`

Two resource files for each culture: