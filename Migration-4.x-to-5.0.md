### ExpressLocalizationOptions
 - `RequestLocalizationOptions` property setup moved to startup
#### Old setup:
It was a part of `ExpressLocalizationOptions`:
````cs
service.AddExpressLocalization<LocSource>(ops =>
{
    // ...
    ops.RequestLocalizationOptions = o => 
    {
        o.SupportedCultures = cultures;
        o.SupportedUICultures = cultures;
        o.DefaultRequestCulture = new RequestCulture("en");
    };
});
````

#### New setup
````cs
services.Configure<RequestLocalizationOptions>(ops =>
{
    ops.SupportedCultures = cultures;
    ops.SupportedUICultures = cultures;
    ops.DefaultRequestCulture = new RequestCulture("en");
});

service.AddExpressLocalization<LocSource>(ops =>
{
    // ...
});
````

### RouteSegmentRequestCultureProvider
Provides localization based on `{culture}` route segment e.g. `/en/Index`.
In previous versions it was automatically inserted to the `RequestCultureProviders`. New setup requires manually adding it.
````cs
services.Configure<RequestLocalizationOptions>(ops =>
{
    // ...
    ops.RequestCultureProviders.Insert(0, new RouteSegmentRequestCultureProvider(cultures));
});
````