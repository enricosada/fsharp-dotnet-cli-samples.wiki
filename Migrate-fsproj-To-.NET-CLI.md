# OBSOLETE

**DOESNT WORK WITH PREVIEW1 WITHOUT CHANGES, is not updated, but the procedure is the same**

**SEE SUAVE AS EXAMPLE** 

- Suave: https://github.com/SuaveIO/suave/
- Suave .NET Core example: https://github.com/SuaveIO/Suave-CoreCLR-sample

The idea is not to convert everything to project.json

It's possibile to:

- build .NET 4.0/mono package as usual (fake/paket/rake/msbuild)
- build .NETStandard1.5 package with project.json and .NET Core SDK
- add built .NETStandard1.5 to the original package with `dotnet mergenupkg` ( https://github.com/enricosada/dotnet-mergenupkg )

## Contents
1. <a href="#fsproj_to_project_json">Convert existing fsproj to project.json</a>
1. <a href="#test_project_net46">Create a test project to smoke check the library</a>
1. <a href="#add_netcore_target">add NET Core framework</a>
1. <a href="#fix_netcore_errors">Fix all build errors</a>
1. <a href="#test_project_netcore">add NET Core framework to test project</a>
1. <a href="#appveyor">add Appveyor build using .NET CLI</a>
1. <a href="#travisci">add Travis build using .NET CLI</a>

## Summary

The idea is to:

- convert fsproj to .NET CLI and `project.json`
- build the project with .NET CLI using framework .NET 4.6 
- create a smoke test to check .NET 4.6 works
- add .NET Core (`netstandard1.5`) framework
- fix errors and recheck with same test project

This project use [FsCheck](github.com/fscheck/FsCheck) as an example

Other sources are:

- [FsCheck .NET cli pr](https://github.com/fscheck/FsCheck/pull/212)

Older migrations, using deprecated `dnxcore50` framework (but .NET Full => .NET Core errors are the same)

- [Argu .NET cli pr](https://github.com/fsprojects/Argu/pull/47)
- [Suave .NET cli pr](https://github.com/SuaveIO/suave/pull/395)
- [fsproject/FsSrGen](github.com/fsprojects/FsSrGen)

<a name="fsproj_to_project_json" />
## Convert existing fsproj to project.json

The `project.json` it's parallel to .fsproj, you can add it without changing the `fsproj`

#### Create the project.json is the same directory of fsproj

1. cd in the `fsproj` directory
1. exec `dotnet new --lang f#` to create a new project with `project.json` ( [37bbdcf](https://github.com/fscheck/FsCheck/pull/212/commits/37bbdcf28dba7c5d18f4e4a0ca52e2482810f47f) )
   
   Expected:
   ```
   Created new F# project in e:\github\FsCheck\src\FsCheck.
   ```

1. Remove the generated file `Program.fs` (the main of console app) ( [781e72c](https://github.com/fscheck/FsCheck/pull/212/commits/781e72c8e4befb25efcd5baa5d7435aa388944f8) )

   Remove also the `"Program.fs",` from the property `compileFiles` in `project.json` 

   The useful files are:

   - `Nuget.config` contains the dev nuget feed of .NET cli and F#
   - `project.json` the project file, like the old `.fsproj`

1. If it's a library, remove the `"emitEntryPoint": true` from `project.json` ( [a762f8d](https://github.com/fscheck/FsCheck/pull/212/commits/a762f8dd4309a3f813a334f51c1b8bc1b68b0bea) )

   The `emitEntryPoint` property specify if a project is a console app (`true`) or a library (`false` or not specified)

#### Add the source files in `project.json`

Add all the files from fsproj inside the `compileFiles` property in `project.json` ( [99de1c2](https://github.com/fscheck/FsCheck/pull/212/commits/99de1c29cf4c7e88796d130082aa7583f207baaf) )

The source files are these with xml element `<Compile />` 

```xml
<Compile Include="Utils.fs" />
```
   
to property `compileFiles` in `project.json`
   
```
"Utils.fs",
```

**TIP** If a file has `\\` in path, use `/` instead, less problem with escaping json  
**NOTE** All path are relative to `project.json`, like msbuild .fsproj  
**NOTE** The `<Link>` msbuild property is not supported by `project.json`, it use the file system tree, ignore it  

#### [OPTIONAL] Add the .NET 4.6 framework

Let's add back the .NET 4.6 references

1. Move the `dependencies` property inside `netstandard1.5` ( [a542f4f](https://github.com/fscheck/FsCheck/pull/212/commits/a542f4f4d2f42e61ff36e87565723507cac3a92f) )

   ```json
   "dependencies": {
     "Microsoft.FSharp.Core.netcore": "1.0.0-alpha-160316",
     "Microsoft.NETCore.App": {
       "type": "platform",
       "version": "1.0.0-rc2-23925"
     }
   },
   ```
   
   into  `framework`.`netstandard1.5`
   
   ```
   "frameworks": {
     "netstandard1.5": {
       "dependencies": {
         "Microsoft.FSharp.Core.netcore": "1.0.0-alpha-160316",
         "Microsoft.NETCore.App": {
           "type": "platform",
           "version": "1.0.0-rc2-23925"
         }
       },
       "imports": [
         "portable-net45+win8",
         "dnxcore50"
       ]
     }
   }
   ```
   
   **NOTE** `project.json` doesnt support comments
   
1. In `project.json` add `net46` inside `frameworks` ( [0cc9c8a](https://github.com/fscheck/FsCheck/pull/212/commits/0cc9c8ae6e48d6409510b844d81fb34023981135) )

   Now `frameworks` is like
   
   ```json
   "frameworks": {
       "net46": { },
       "netstandard1.5": {
   ```

1. Add all framework (GAC) reference of the `.fsproj` to `project.json` ( [c9e8d64](https://github.com/fscheck/FsCheck/pull/212/commits/c9e8d64afdbb3cc705a093e6cc0d2b4c8d5f6038) )

   Only framework assemblies (no nugets)
   Except `mscorlib`, `FSharp.Core` add all `<Reference />` to `frameworkAssemblies` under `net46`

   An example:
   
   From
   
   ```xml
   <Reference Include="System" />
   <Reference Include="System.Core" />
   <Reference Include="System.Xml" />
   ```
   
   To
   
   ```json
   "net46": { 
       "frameworkAssemblies": {
           "System": "",
           "System.Core": "",
           "System.Xml": ""
       }
   }
   ```
   
1. Add FSharp.Core and nuget packages ( [84daf2f](https://github.com/fscheck/FsCheck/pull/212/commits/84daf2f4c3d1d8bdde83efb15249098041decdfd) )

   This example use the `FSharp.Core`  nuget package, not the GAC version
   You can use the GAC version inside `frameworkAssemblies`, but it's better use the nuget package
   
   Add a `dependency` property under `net46` with all packages **and version**

   An example:
   
   ```json
   "net46": { 
       "dependencies": {
           "FSharp.Core": "4.0.0.1"
       },
       "frameworkAssemblies": {
   ```
   
   Add also the used nuget packages

   **NOTE** the order of properties or packages doesnt matter, but specific version yes  
   **TIP** the `fsproj` or nuget `packages.config` or `paket.lock` contains the exact version used  

1. The .NET 4.6 version is ready, build it!

   - `cd` in the project directory
   - `dotnet restore` should restore all packages
     
     Expected output (and exit code 0):
     
     ```
     log  : Restoring packages for e:\github\FsCheck\src\FsCheck\project.json...
     info : Committing restore...
     log  : Writing lock file to disk. Path: e:\github\FsCheck\src\FsCheck\project.lock.json
     log  : e:\github\FsCheck\src\FsCheck\project.json
     log  : Restore completed in 2201ms.

     NuGet Config files used:
        e:\github\FsCheck\src\FsCheck\NuGet.Config
        C:\Users\e.sada\AppData\Roaming\NuGet\NuGet.Config

     Feeds used:
        https://dotnet.myget.org/F/dotnet-core/api/v3/index.json
        https://api.nuget.org/v3/index.json
        https://www.myget.org/F/fsharp-daily/api/v3/index.json
     ```
   
   - `dotnet build --framework net46` to compile the project using only the .NET 4.6 framework

     **NOTE** `dotnet build` build all frameworks inside `project.json`
     **NOTE** to build only `net46` use `--framework`, like `dotnet build --framework net46`
   
     Expected output (and exit code 0):
     
     ```
     Compiling FsCheck for .NETFramework,Version=v4.6

     Compilation succeeded.
         0 Warning(s)
         0 Error(s)

     Time elapsed 00:00:13.6352964
     ```
     
   - add ignore of `project.lock.json` (in .gitignore), it should never go inside repository ( [4bfa34c](https://github.com/fscheck/FsCheck/pull/212/commits/4bfa34ca9e43639b87a6583380f88874558e50e2) )
     
   - Check if file `<projectdir>/bin/Debug/net46/<projectdirname>.dll` exists
   
     **NOTE** the name of assembly is always the name of directory with a `project.json` project  
     **TIP** if you want to change the name, create a dir with the new name and reference files with relative path in `project.json`  

<a name="test_project_net46" />
## [Optional] Create a test project to smoke check the library

Let's create a test project to smoke test the library.  
It's not the full suite of test, only to check it's working

**TIP** It's possibile to move it in another directory (like `<root>/test` ) when the migration is done  
**TIP** You can use also `dotnet test` with `xunit`, see the page [dotnet-test](TODO)  

1. Create in the parent directory a new directory `<projectname>.Dotnetcli.Tests`
1. `cd` inside that directory
1. `dotnet new --lang f#` to create the project ( [4409899](https://github.com/fscheck/FsCheck/pull/212/commits/4409899f925d5846e017bd67dbc231e493dd6562) )
1. remove `dependencies` and change framework to `net46`
1. Add a project reference to the project ( [0fd7fc1](https://github.com/fscheck/FsCheck/pull/212/commits/0fd7fc198571779ffa837d5d773321c5c96f64ab) )

   In the `project.json` of test project, add the reference to project (in the example is `FsCheck`)
   
   ```json
   "frameworks": {
       "net46" : { 
           "dependencies": {
               "FsCheck":  { "version": "1.0.0", "type": "build" }
           }
       }
   }
   ```
1. Build it!
   
   - in the test project directory
   - `dotnet restore`
   - `dotnet build`
   
     The expected output ( see the `FsCheck` project is rebuilt if needed ):
     
     ```
     Project FsCheck (.NETFramework,Version=v4.6) was previously compiled. Skipping compilation.
     Compiling FsCheck.Dotnetcli.Tests for .NETFramework,Version=v4.6

     Compilation succeeded.
        0 Warning(s)
        0 Error(s)

     Time elapsed 00:00:05.3692070
     ```
   - Run it! with some arguments `a` and `b`
   
     The built binary is in the `bin/<configuration>/<framework>/<os>/<projectname>.exe`

     **TIP** you can execute the .exe directly or use `dotnet run --framework net46 -- a b`

     Execute:
   
     `.\bin\Debug\net46\win7-x64\FsCheck.Dotnetcli.Tests.exe a b`
    
     Output:
     
     ```
     Hello World!
     [|"a"; "b"|]
     ```
   
   - Add your specific tests ( [303519c](https://github.com/fscheck/FsCheck/pull/212/commits/303519c727cb0483cd6419c00eb6ea86d458c908) )
   - Build and run the test project to check it's working

<a name="add_netcore_target" />
## add NET Core framework

1. Move back to the project directory
1. **If Library**, fix in `project.json` the `dependencies` of .NET Core framework (`netstandard1.5` alias) ( [ec177ae](https://github.com/fscheck/FsCheck/pull/212/commits/ec177aeb1e67a3005389b309c630b1d3d0bae4dd) )

   Instead of `Microsoft.NETCore.App` use the `NETStandard.Library`
   
   **NOTE** the version of `NETStandard.Library` is `1.5` not `1.0` (`1.5` like `netstandard1.5`)
   
   ```json
   "frameworks": {
     "net46": { 
       ...
     },
     "netstandard1.5": {
       "dependencies": {
         "Microsoft.FSharp.Core.netcore": "1.0.0-alpha-160316",
         "NETStandard.Library": "1.5.0-rc2-23925"
       },
       "imports": [
         "portable-net45+win8",
         "dnxcore50"
       ]
     }
   ```
1. Copy the `net46` nuget dependencies in the `dependancies` node

   **NOTE** it's ok the FSharp.Core package name is different
   **TIP** if a package doesnt support netcore, maybe there is a dev built package, ask package team
   **TIP** You can add additional nuget feeds inside `Nuget.config`
   
1. The `project.json` is changed, so redo `dotnet restore`
1. Now when can try to build it, do `dotnet build` to build all configuration

   **TIP** `dotnet build` build all frameworks  
   **TIP** to build only `netstandard1.5` use `--framework`, like `dotnet build --framework netstandard1.5`  

1. Now the build should fail with errors, it's ok

   - maybe some reference are missing (for example `System.Xml` is not in standard library anymore)
   - .NET Desktop <-> .NET Core differences

<a name="fix_netcore_errors" />
## Fix all build errors

See more info in the [Migration-NETCore-Common-Issues](TODO)

1. Fix all missing packages

   You can check all packages used in `project.json.lock`

   - add packages in the `dependancies` under `netstandard1.5` in `project.json`
   - `dotnet restore` required because `project.json` changed
   - `dotnet build`
   - GOTO 10

   **TIP** version suffix is usually the same of `NETStandard.Library`, so in this example is `-rc2-23925`
   **NOTE** check the `dotnet restore` output  
   
      For example in another conversion (Argu) adding `"System.Xml.XmlDocument": "4.0.0-rc2-23811"`, but
      got the warning
      
      ```
      warn : Dependency specified was System.Xml.XmlDocument (>= 4.0.0-rc2-23811) but 
      ended up with System.Xml.XmlDocument 4.0.1-rc2-23811.
      ```
      
      That mean you can change the version inside `project.json` to `4.0.1-rc2-23811` directly

1. Fix all code errors ( [e983b06](https://github.com/fscheck/FsCheck/pull/212/commits/e983b0609563ace31bd56aa7b83daf4148839ae8) )

   **NOTE** You can use compiler directive `NETSTANDARD1_5` to `#if` the code for framework `netstandard1.5`
   **NOTE** each framework define an upper case alias, so `net46` define `NET46` compiler directive
 
   If you change only the source files (.fs), you can do `dotnet build` only
   
   For big missing features, it's easier to #ifdef out the not supported code

   ```fsharp
   #if NETSTANDARD1_5
      //netcore
   #else
      //else
   #endif
   ```
   
   **TIP** F# 4.0 syntax help `#if !NETSTANDARD1_5`
   **TIP** F# 4.0 syntax help `#if PCL || NETSTANDARD1_5`

1. If there strange errors, f# netcore is beta, so submit a bug report in the [Microsoft/visualfshar repo](https://github.com/Microsoft/visualfsharp/issues)

<a name="test_project_netcore" />
## add NET Core framework to test project

1. Add `netstandard1.5` framework and `dependancies` ( [5ce86a0](https://github.com/fscheck/FsCheck/pull/212/commits/5ce86a0601adf878b8a213fae918eb11c32e3ed4) )

   ```json
  "frameworks": {
    "netstandard1.5" : { 
      "dependencies": {
        "FsCheck":  { "version": "1.0.0", "type": "build" },
        "Microsoft.NETCore.App": {
          "type": "platform",
          "version": "1.0.0-rc2-23925"
        }
      },
      "imports": [
        "portable-net45+win8",
        "dnxcore50"
      ]
    },
    "net46" : {
   ```

1. `cd` in test project directory
1. `dotnet restore`
1. `dotnet build` to check it's ok (it' optional because `dotnet run` build too)
1. `dotnet run --framework netstandard1.5 -- a b` run with arguments `a` `b`

<a name="#appveyor" />
## Add Appveyor build using .NET CLI

See https://github.com/enricosada/fsharp-dotnet-cli-samples/blob/master/appveyor.yml for a working version 

the script download an install the binaries in a subdirectory `.dotnetcli`, and add it to `PATH`

<a name="#travisci" />
## Add Travisci build using .NET CLI

See https://github.com/enricosada/fsharp-dotnet-cli-samples/blob/master/.travis.yml for a working version 

the script download an install the binaries in a subdirectory `.dotnetcli`, and add it to `PATH`
