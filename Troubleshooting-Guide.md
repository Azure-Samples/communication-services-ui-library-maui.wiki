## Development on Mac environment

### Unable to create package spec for project

<img width="1382" alt="Screenshot 2024-06-25 at 11 48 46 AM" src="https://github.com/Azure-Samples/communication-services-ui-library-maui/assets/99507832/84fb1485-8656-4264-ba67-48f6abdc00d6">

If you are using visual studio in mac for your MAUI project, the visual studio 2022 automatically always downloads & installs dotnet-7 whereas the project requires dotnet-8. If there is not global configuration to tell your dotnet projects to point to or use dotnet-8 to package or build your project, the visual studio by default tries with dotnet-7 to build it. 

In that case, you can do the following -

To check the available versions of dotnet in the system, you can run
`dotnet sdk check`

Then specify which version you want to use your project to use. You can set the version as global config and your project will use it.
`dotnet new globaljson --sdk-version <installed sdk versions of .NET>`

Reference - https://stackoverflow.com/questions/68958170/how-to-choose-a-particular-dotnet-core-sdk-when-publishing-dotnet-app#:~:text=You%20can%20set%20a%20common%20version%20to%20be,are%20not%20aware%29%20use%20-%20dotnet%20sdk%20check



