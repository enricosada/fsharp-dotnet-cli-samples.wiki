The [.NET CLI](https://github.com/dotnet/cli/) beta it's in the `rel/1.0.0` branch

The [.NET CLI README](https://github.com/dotnet/cli/blob/rel/1.0.0/README.md) show:
- the repo build status for all the supported os
- url for latest nightly binaries (zip and installers)

But green dotnet cli doesnt mean F# works, so if `latest` dotnet/cli doesnt 
works, the `lkg` should

- Latest release ( `latest` )
- Latest known good ( `lkg` ) dotnet cli with f# support working

## Last known good version

`lkg` is version `1.0.0-beta-002071`


| Alias      | Windows               | Mac OS X	              | Ubuntu 14.04          |
|------------|-----------------------|------------------------|-----------------------| 
| **latest** | :x: KO                | :x: KO                 | :x: KO                |
| **lkg**    | :white_check_mark: OK | :white_check_mark: OK  | :white_check_mark: OK |


For latest binaries/installers, see [dotnet/cli README](https://github.com/dotnet/cli/blob/rel/1.0.0/README.md)

To download a specific version, see <a href="#download-specific-version">How to download a specific .NET CLI version</a>

Last known good binaries:

| OS           | Binaries                  |
|--------------|---------------------------|
| Windows      | [.zip][winx64-lkg-zip]    |
| Mac OS X     | [.tar.gz][osx-lkg-zip]    |
| Ubuntu 14.04 | [.tar.gz][ubuntu-lkg-zip] |


## Common issues

- `latest` doesnt work
    - why: ref https://github.com/dotnet/cli/issues/2157
    - workaround: none

- pdb doesnt work (file exists but is empty):
    - why: portable pdb support is in progress in F#
    - workaround: none
    - affect: `lkg`, `latest`

<a name="win-issues" />
### Known Windows issues

<a name="osx-issues" />
### Known Mac OS X issues

- `dotnet restore` error "Too many open files"
   - `FIX` increment file handle limit:  

      ```
      ulimit -n 1024
      ```

<a name="ubuntu-issues" />
### Known Ubuntu issues


<a name="download-specific-version" />
## How to download a specific .NET CLI version
 
The specific version url (both zip and installers) can be obtained replacing `Latest` with the version (like `1.0.0-beta-002071`)

If the latest binaries url is

```
https://dotnetcli.blob.core.windows.net/dotnet/beta/Binaries/Latest/dotnet-dev-ubuntu-x64.latest.tar.gz
```

The `1.0.0-beta-002071` is:

```
https://dotnetcli.blob.core.windows.net/dotnet/beta/Binaries/1.0.0-beta-002071/dotnet-dev-ubuntu-x64.1.0.0-beta-002071.tar.gz
```



[winx64-lkg-zip]: https://dotnetcli.blob.core.windows.net/dotnet/beta/Binaries/1.0.0-beta-002071/dotnet-dev-win-x64.1.0.0-beta-002071.zip
[osx-lkg-zip]: https://dotnetcli.blob.core.windows.net/dotnet/beta/Binaries/1.0.0-beta-002071/dotnet-dev-osx-x64.1.0.0-beta-002071.tar.gz
[ubuntu-lkg-zip]: https://dotnetcli.blob.core.windows.net/dotnet/beta/Binaries/1.0.0-beta-002071/dotnet-dev-ubuntu-x64.1.0.0-beta-002071.tar.gz


