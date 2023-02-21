# .NET MAUI Known Issues

You may encounter the following known issues in addition to [verified issues](https://github.com/dotnet/maui/issues?q=is%3Aopen+is%3Aissue+label%3As%2Fverified+label%3At%2Fbug). Each may include workarounds, mitigations, or expected resolution timeframes.

Related known issues:
* [.NET for iOS](https://github.com/xamarin/xamarin-macios/wiki/Known-issues-in-.NET8)
* [.NET for Android](https://github.com/xamarin/xamarin-android/wiki/Known-issues-in-.NET)

## .NET 8 Preview 1

When installing .NET MAUI on win-arm64 machines, you might get the error:

```log
Workload ID maui isn't supported on this platform.
```

To work around this, manually patch the `WorkloadManifest.json` files as mentioned [here](https://github.com/xamarin/xamarin-android/blob/main/Documentation/guides/WindowsOnArm64.md).

On macOS, if you encounter a build error related to `mono-aot-cross`:

```log
An error occurred trying to start process '/usr/local/share/dotnet/packs/Microsoft.NETCore.App.Runtime.AOT.osx-x64.Cross.maccatalyst-x64/8.0.0-preview.1.23115.2/Sdk/../tools/mono-aot-cross'. Permission denied
```

To work around the issue, by making the file executable:

```bash
chmod +x /usr/local/share/dotnet/packs/Microsoft.NETCore.App.Runtime.AOT.osx-x64.Cross.maccatalyst-x64/8.0.0-preview.1.23115.2/tools/mono-aot-cross
```

This is tracked in [dotnet/runtime#82201](https://github.com/dotnet/runtime/issues/82201).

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

