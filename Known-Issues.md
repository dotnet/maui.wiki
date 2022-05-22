# .NET MAUI Known Issues

You may encounter the following known issues in addition to [verified issues](https://github.com/dotnet/maui/issues?q=is%3Aopen+is%3Aissue+label%3As%2Fverified+label%3At%2Fbug). Each may include workarounds, mitigations, or expected resolution timeframes.

Related known issues:
* [.NET for iOS](https://github.com/xamarin/xamarin-macios/wiki/Known-issues-in-.NET)

Upcoming services release:
* [6.0.3xx-sr1](https://github.com/dotnet/maui/issues?q=is%3Aopen+is%3Aissue+milestone%3A6.0.3xx-sr1)
* [6.0.3xx-sr2](https://github.com/dotnet/maui/issues?q=is%3Aopen+is%3Aissue+milestone%3A6.0.3xx-sr2)

## .NET MAUI templates do not appear in Visual Studio

When installing both Visual Studio 2022 and .NET 7 preview, the .NET MAUI templates may not appear in Visual Studio 2022. To build .NET MAUI projects you must use the latest stable release of .NET 6.

.NET MAUI will be included in a future preview of .NET 7, at which time you could use .NET MAUI side by side from both stable and preview versions. 

#### Workaround

Either do not install .NET 7, uninstall .NET 7, or install the .NET MAUI templates from the dotnet CLI. Please be aware that installing from the CLI may perpetuate the issue when upgrading Visual Studio in the future, for which the solution would be to uninstall the templates from the CLI before installing the new version of Visual Studio 2022 that is .NET MAUI compatible with both .NET 6 and .NET 7.

## Some Platform Specifics are not available in .NET MAUI

Platform specifics are APIs built into .NET MAUI for exercising features specific to only one platform. [Issue #5856](https://github.com/dotnet/maui/issues/5856) is tracking the known gaps compared to [Xamarin.Forms](https://docs.microsoft.com/xamarin/xamarin-forms/platform/) including:

### Android

- Button 
    - UseDefaultPadding
    - UseDefaultShadow
- NavigationPage 
    - BarHeight

### iOS
- NavigationPage 
    - HideNavigationBarSeparator 
    - StatusBarTextColorMode
- Page
    - UseSafeArea
    - PrefersHomeIndicatorAutoHidden
    - PrefersStatusBarHidden 
    - PreferredStatusBarUpdateAnimation
- VisualElement 
    - BlurEffect 
    - CanBecomeFirstResponder
 
### Windows
- FlyoutPage 
    - CollapseStyle 
    - CollapsedPaneWidth
- Page
    - ToolbarPlacement
- TabbedPage
    - HeaderIconsEnabled
- WebView 
    - ExecutionMode
    - IsJavaScriptAlertEnabled

#### Workaround

Use handlers to exercise these APIs at the platform level. See [Customize .NET MAUI controls with handlers](https://docs.microsoft.com/en-us/dotnet/maui/user-interface/handlers/customize) and [Invoke platform code](https://docs.microsoft.com/en-us/dotnet/maui/platform-integration/invoke-platform-code).

## Maps control is unavailable

The [`Xamarin.Forms.Maps`](https://docs.microsoft.com/xamarin/xamarin-forms/user-interface/map/) NuGet or an alternative control from .NET MAUI is not available in .NET 6.

#### Workaround

For platforms such as Android, iOS, and Mac Catalyst that provide maps controls, you can create a handler to surface those controls in .NET MAUI. See [Customize .NET MAUI controls with handlers](https://docs.microsoft.com/en-us/dotnet/maui/user-interface/handlers/customize) and [Creating a .NET MAUI Maps Control](https://www.cayas.de/blog/dotnet-maui-custom-map-handler) blog post.

For platforms without a native control, you can use a web based map and host that within a `WebView`.

