# iOS Known Issues
## Windows

### iOS bindings on Windows
* Building the iOS.CallingUI.Binding project will generate a new `.dll` that might not work correctly. It seems to be missing access to the underlying dependency framework files. 
* Building the MyMauiApp for iOS platform may cause a run time error because it is unable to access the underlying framework file properly. 
* When Windows machine is paired to MacOS and trying to build remotely to simulator / device will result in build errors. Windows machine is looking for frameworks in a location on the Mac machine that seems to be missing. 

# MAUI Known Issues

1. Local and remote participant avatar image resource id is not found in android platform code [Maui repo issue](https://github.com/dotnet/maui/issues/13151)