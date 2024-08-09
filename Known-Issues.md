# MAUI Known Issues
### iOS Known Issues
#### iOS bindings on Windows
* Building the iOS.CallingUI.Binding project will generate a new `.dll` that might not work correctly. It seems to be missing access to the underlying dependency framework files. 
* Building the MyMauiApp for iOS platform may cause a run time error because it is unable to access the underlying framework file properly. 
* When Windows machine is paired to MacOS and trying to build remotely to simulator / device will result in build errors. Windows machine is looking for frameworks in a location on the Mac machine that seems to be missing. 

### Windows Known Issues
* For error `Severity Code Description Project File Line Suppression State`, `missing .flat`, `Could not find a part of the path` enable long path support [follow](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=registry) or try cloning in shorter file path folder.
* Regarding the demo app error, please try shortening the file path, for example, to `C:\src\csuilib-maui\`. Then, clean and rebuild the project. This should help resolve the issue.

### .NET MAUI Known issues
* [Troubleshooting known issues](https://learn.microsoft.com/en-ca/dotnet/maui/troubleshooting?view=net-maui-8.0)

