To upgrade from .NET 7 to 8:

- Install .NET 8 and the .NET MAUI workload with [Visual Studio 17.8+](https://visualstudio.microsoft.com/vs/preview/), or with the [standalone installer](https://dotnet.microsoft.com/download/dotnet/8.0) and `dotnet workload install maui` command.
- Change your target framework references from `net7.0-*` to `net8.0-*`


We recommend also adding explicit package references to .NET MAUI NuGet packages:

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.Maui.Controls" Version="$(MauiVersion)" />
  <PackageReference Include="Microsoft.Maui.Controls.Compatibility" Version="$(MauiVersion)" />
</ItemGroup>
```

The `$(MauiVersion)` variable is referenced from the version of .NET MAUI you have installed. You may override this by adding `<MauiVersion></MauiVersion>` to the csproj like this:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFrameworks>net8.0-android;net8.0-ios</TargetFrameworks>
    <UseMaui>True</UseMaui>
    <MauiVersion>8.0.0-preview.6.23329.7</MauiVersion>
...
```

This is useful when using ad-hoc builds from the [Nightly Feed](https://github.com/dotnet/maui/wiki/Nightly-Builds) or builds downloaded from pull requests.