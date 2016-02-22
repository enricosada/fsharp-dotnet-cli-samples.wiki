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

### project.json

The .NET CLI docs are usually ok, the f# specifics are

- `compilerName`
- `compileFiles`
- use `Microsoft.FSharp.Core.netcore` as dependency

Use the fsc compiler, bundled with .NET cli:

```json
"compilerName": "fsc",
```

The F# language require files in order, the `project.json` provide the `compileFiles` property

```json
"compileFiles": [
    "A.fs",
    "B.fs",
    "C.fs"
],
```

The `Microsoft.FSharp.Core.netcore` package contains the `FSharp.Core` built for .NETCore 

```json
"dependencies": {
    "Microsoft.FSharp.Core.netcore": "1.0.0-alpha-151221",
},
```

The `Microsoft.FSharp.Core.netcore` it's in the `https://www.myget.org/F/fsharp-daily/` feed, so the `Nuget.Config` should contain

```xml
<add key="fsharp-daily" value="https://www.myget.org/F/fsharp-daily/api/v3/index.json" />
```
