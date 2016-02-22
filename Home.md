# F# samples using .NET CLI

F# and the .NET CLI working together.

This wiki want to track current status, missing or not working features and workaround

## How to

1. Install .NET cli from http://dotnet.github.io/getting-started/
2. The tutorial in http://dotnet.github.io/getting-started/ works, but `dotnet new` require an argument `--lang f#`

An example:

- `mkdir helloworld` , create a dir for the new app
- `cd helloworld` 
- `dotnet new --lang f#` , create in current directory a sample console app
- `dotnet restore` , restore packages from nuget
- `dotnet build` , build the project
- `dotnet run arg0 arg1` , run the app

