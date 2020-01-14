DataAnnotations localization setup is already done during the express setup in `startup.cs` file for [razor pages][1] or [MVC][2].

All we have to do is just provide an error message to the relevant attribute or a `Name` value for `Display` attribute:

````cs
[Required(ErrorMessage = "The {0} field is required.")]
[Display(Name = "Full name")]
public string Name { get; set; }
````

And for easier implementation, you can find all default framework error messages for data annotations, model binding and identity errors predefined under [`LazZiya.ExpressLocalization.Messages`][3] namespace.

So we can use the already defined messages as below:

````cs
using LazZiya.ExpressLocalization.Messages

[Required(ErrorMessage = DataAnnotationsErrorMessages.RequiredAttribute_ValidationError)]
[Display(Name = "Full name")]
public string Name { get; set; }
````

See all [`DataAnnotationsErrorMessages`][4]

[1]:https://github.com/LazZiya/ExpressLocalization/wiki/Setup-for-Razor-Pages
[2]:https://github.com/LazZiya/ExpressLocalization/wiki/Setup-for-mvc
[3]:https://github.com/LazZiya/ExpressLocalization/tree/master/LazZiya.ExpressLocalization/Messages
[4]:https://github.com/LazZiya/ExpressLocalization/blob/master/LazZiya.ExpressLocalization/Messages/DataAnnotationsErrorMessages.cs