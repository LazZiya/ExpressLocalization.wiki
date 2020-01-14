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