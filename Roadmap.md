
## **.NET MAUI 8 and 9 Servicing updates**

.NET MAUI is serviced on the [.NET monthly cadence](https://docs.microsoft.com/en-us/dotnet/core/releases-and-support). 

Issues are prioritized by usage across feature areas and platforms, by severity, and by opportunity.

For more information:
- [.NET MAUI SDK Ongoing](https://github.com/orgs/dotnet/projects/194) project
- [Service releases - early access and general availability](https://github.com/dotnet/maui/issues/20159)
- [.NET Support Policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)
- [.NET MAUI Support Policy](https://dotnet.microsoft.com/platform/support/policy/maui)

## **.NET 10**

Our top theme for this release is to improve the overall quality of the product to increase your success in quickly delivering multi-platform applications with .NET. 

We have seen a large increase in the number of contributions from the community this past year, and are investing in shepherding those more efficiently into the product.

### Additional themes:

- Improve application performance
- Improve test coverage
- Improve debug and error reporting across native and managed code
- Improve efficiency of creating platform bindings

### Areas of investment:

- Resolving high impact issues
- Updating platform bindings for Android API 36 and Xcode 26
  - Xcode Roslyn binding generation (experimental)
- Shell navigation
- Safe Area layout
- MediaPicker optimization
- Hybrid app experiences for [Blazor hybrid](https://github.com/dotnet/maui/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22.NET%2010%20Planning%22%20label%3Aarea-blazor%20-label%3At%2Fbug) and [HybridWebView](https://github.com/dotnet/maui/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22.NET%2010%20Planning%22%20label%3Aarea-controls-hybridwebview%20-label%3At%2Fbug%20)
- Aspire integration
- XAML - global and implicit xmlns
- XAML source generation (experimental)
- Native AOT and CoreCLR runtimes for Android (experimental)

### Proposed deprecations:

- CollectionView iOS handler - new handler is opt-in with .NET 9 and will replace the default
- ListView - use CollectionView for a BindableLayout instead
- TableView - use CollectionView for a BindableLayout instead
- MessagingCenter - use the .NET Community Toolkit MVVM instead
- Tizen - move to its own repository where it can be managed independently

Items in progress and under consideration may be found here:

- [.NET 10 Planning Board](https://github.com/dotnet/maui/milestone/63)
