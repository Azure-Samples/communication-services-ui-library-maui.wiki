## Mac Troubleshoots

### Unable to create package spec for project

<img width="1382" alt="Screenshot 2024-06-25 at 11 48 46 AM" src="https://github.com/Azure-Samples/communication-services-ui-library-maui/assets/99507832/84fb1485-8656-4264-ba67-48f6abdc00d6">

If you are using visual studio in mac for your MAUI project, the visual studio 2022 automatically always downloads & installs dotnet-7 whereas the project requires dotnet-8. If there is not global configuration to tell your dotnet projects to point to or use dotnet-8 to package or build your project, the visual studio by default tries with dotnet-7 to build it. 

In that case, you can do the following -

To check the available versions of dotnet in the system, you can run
`dotnet sdk check`

Then specify which version you want to use your project to use. You can set the version as global config and your project will use it.
`dotnet new globaljson --sdk-version <installed sdk versions of .NET>`

Reference - https://stackoverflow.com/questions/68958170/how-to-choose-a-particular-dotnet-core-sdk-when-publishing-dotnet-app#:~:text=You%20can%20set%20a%20common%20version%20to%20be,are%20not%20aware%29%20use%20-%20dotnet%20sdk%20check

### Unable to create package spec for project for iOS Bindings

When you run `./iOSFramework.sh -d` and it fails for some package not being there, please run `pod install --repo-update` in the iOS pods.
Because it caches the previous versions and may not install the updated ones and may not download the updated framework, you have to delete all the **Framework** folders and then run `./iOSFramework.sh -d` for having a clean install. 

### MAUI Android Binding Build Errors

* Uninstall dotnet workloads for MAUI 
* Uninstall dotnet from the system
* Uninstall or remove Visual Studio 
* Install Visual Studio
* Install dotnet-8 (dotnet version that gets installed is dotnet-7 with latest visual studio)
* Configure dotnet-8 globally for the project by running `dotnet new globaljson --sdk-version <installed sdk versions of .NET>`
* Build each binding for Android separately 
* Finally build the application


### Failed to run application on iOS device 

iOS deployment on physical device might fail after a successful build at iOS binding and the MAUI application as well. That is because, MAUI requires apple development provisioning profile setup at the Visual Studio to run the application on an apple device. 

Here is the guide on how to do so - https://learn.microsoft.com/en-us/previous-versions/xamarin/cross-platform/macios/apple-account-management?tabs=macos

More resources on running on iOS devices or simulators - https://stackoverflow.com/questions/73021473/net-maui-unable-to-debug-ios-on-simulator-or-phone

### MAUI related common issues

Please follow [MAUI troubleshoot guide](https://learn.microsoft.com/en-us/dotnet/maui/troubleshooting?view=net-maui-8.0) to fix issues related to MAUI.