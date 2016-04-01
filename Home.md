# F# and the .NET CLI working together.

The .NET cli it's language agnostic, so all tutorials should work with F# too.

The .NET cli is in beta and development is in progress, F# support for NETCore and dotnet/cli too.

This wiki want to track current status ( not working features and workarounds )
and details useful for F#, if someone want to try it before the docs are updated

## Current status of F# and .NET CLI

Last know good version: `1.0.0-beta-002071`

| Windows               | Mac OSX               | Ubuntu                |
|-----------------------|-----------------------|-----------------------|
| :white_check_mark: OK | :white_check_mark: OK | :white_check_mark: OK |

more info about [Current Status](Status) of .NET CLI and F#

A [Changelog](Changelog) for info

## How to start with .NET CLI

1. Install .NET cli from http://dotnet.github.io/getting-started/
2. The tutorial in http://dotnet.github.io/getting-started/ works, but `dotnet new` require the `--lang f#` argument

Or read the [Getting Started](Getting-Started) wiki page

## How to migrate an existing fsproj project to .NET Core using .NET cli 

See [Migration guide](Migrate-fsproj-To-.NET-CLI)

After a project is built with .NET CLI, it's possibile to add built .NET Core assemblies to an 
existing nuget package, to support .NET Core

## More info

- [Sample projects](Sample-Projects) of repository https://github.com/enricosada/fsharp-dotnet-cli-samples
- [project.json](project.json) info about f# and project.json

## How to help

the dotnet/cli, fsharp and docs are all OSS

- This wiki is public
- The [dotnet/cli repo](https://github.com/dotnet/cli/) ( ref [F# support issue](https://github.com/dotnet/cli/issues/586) )
- The [dotnet/cli website](https://github.com/dotnet/dotnet.github.io) and [.net core docs](https://github.com/dotnet/core-docs) 
- The [visualfsharp repo](https://github.com/Microsoft/visualfsharp/) ( ref [How to help with building F# for the CoreCLR](https://github.com/Microsoft/visualfsharp/issues/688) )
- This [repo](https://github.com/enricosada/fsharp-dotnet-cli-samples), to write samples
