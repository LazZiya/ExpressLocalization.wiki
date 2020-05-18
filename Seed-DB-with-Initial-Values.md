## Seed DB with initial values for ExpressLocalization

Under `Data` folder create a new file for seeding initial localization values, in the below sample I'm adding two cultures (en, tr) to the cultures table, and a few localized strings to the resources table.
````cs
public static class SeedInitialDBValues
{
    public static void SeedCultures(this ModelBuilder modelBuilder)
    {
        // Seed initial data for localization stores
        modelBuilder.Entity<ExpressLocalizationCulture<int>>().HasData(
            new ExpressLocalizationCulture<int> { IsActive = true, IsDefault = true, Name = "en" },
            new ExpressLocalizationCulture<int> { IsActive = true, IsDefault = false, Name = "tr" }
            );
    }

    public static void SeedLocalizedData(this ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<ExpressLocalizationEntity<int>>().HasData(
            new ExpressLocalizationEntity<int> { ID = 1, CultureName = "tr", Key = "Welcome", Value = "Hoşgeldiniz" },
            new ExpressLocalizationEntity<int> { ID = 2, CultureName = "tr", Key = "Home", Value = "Anasayfa" },
            new ExpressLocalizationEntity<int> { ID = 3, CultureName = "tr", Key = "Privacy", Value = "Gizlilik" }
        );
    }
}
````
Then call these methods in `ApplicationDbContext`:
````cs
protected override void OnModelCreating(ModelBuilder builder)
{
    builder.SeedCultures();
    builder.SeedLocalizedData();
            
    base.OnModelCreating(builder);
}
````
Finally, add a new migration:
````
add-migration SeedExpressLocalizationValues
```` 
and apply it:
````
update-database
````

The initial values are seeded to the database.