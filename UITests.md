## Prerequisites

To run the tests on iOS or Catalyst, you'll need a Mac. To run the tests on Windows, you'll need a Windows machine. Android tests can be run from either platform.

### Structure
```
├──  Controls
│    ├── tests
│    ├── ├── Controls.TestCases.App
│    │   ├── Controls.TestCases.Shared.Tests
```

- *Controls.TestCases.App*: .NET MAUI Sample used for the automated UI tests
- *Controls.TestCases.Shared.Tests*: .NET MAUI library used to define the UI tests

Each platform has a specific UI tests library project where it is possible to add specific tests per platform.

```
├──  Controls
│    ├── tests
│    │   ├── Controls.TestCases.Android.Tests
│    │   ├── Controls.TestCases.iOS.Tests
│    │   ├── Controls.TestCases.Mac.Tests
│    │   ├── Controls.TestCases.WinUI.Tests
```

### Writing Tests
https://github.com/dotnet/maui/blob/main/docs/design/UITesting.md

### Windows 
- make sure a `dotnet tool restore` on the repo home
- Make sure DeveloperMode is turned on
- Install nodejs https://nodejs.org/dist/v18.13.0/node-v18.13.0-x64.msi
- Install Windows App Driver from https://github.com/microsoft/WinAppDriver/releases/tag/v1.2.1 
- Validate you have on your path %USERPROFILE%\AppData\Roaming\npm
    - Note: you may need to restart your machine for this to take effect
- To install Appium run the following as Administrator https://github.com/dotnet/maui/tree/main/eng/scripts/appium-install.ps1

### For Mac

- make sure to run `dotnet tool restore` on the repo home

#### Option 1
- Install nodejs https://nodejs.org/dist/v18.16.0/node-v18.16.0.pkg
- To install Appium run the following as sudo https://github.com/dotnet/maui/tree/main/eng/scripts/appium-install.ps1
- `sudo dotnet pwsh /path/to/scripts/appium-install.ps1`

#### Option 2 (HomeBrew)
- brew install node
- To install Appium run the following script https://github.com/dotnet/maui/tree/main/eng/scripts/appium-install.ps1
- `dotnet pwsh /path/to/scripts/appium-install.ps1`

### Android prerequisites

- You will need to setup the `ANDROID_HOME` and `JAVA_HOME` environment variables so that Appium and `android.cake` can find them.
  - https://developer.android.com/tools/variables
  - [Development guide](https://github.com/dotnet/maui/blob/main/.github/DEVELOPMENT.md) has instructions for setting these variables on a MAC.

- Ensure that you have the Android API 30 SDK installed, with the emulator image for Play store on x86/x64. By default, the tests use that. See screenshot below. If you want to use another image you can specify the `--device` argument, with something like `--device="android-emulator-64_33"` where the 64 means image x86_x64 and 33 indicates the API level.

![image](https://github.com/dotnet/maui/assets/245892/155cfc0e-1cde-4773-a08c-680468b42ed5)

## Running from Visual Studio

- Deploy the app `Control.Sample.UITests` to your simulator, device or on your desktop.
- Build the `Controls.AppiumTests.csproj` so the tests show up on the Test Explorer
- Run the tests

## Running from Visual Studio Code (requires C# Dev Kit with .NET MAUI Extension installed)
- If you don't have your development environment already setup, please consult the [development guide](https://github.com/dotnet/maui/blob/main/.github/DEVELOPMENT.md).
- You'll want to deploy the app first. Go to the Run and Debug window and select the correct project:
 
<img width="418" alt="C# Controls TestCases HostApp" src="https://github.com/user-attachments/assets/9917068f-2908-498c-92c5-8a74726f2973">

However, this will just load the test in the app. To have Appium drive the test, you’ll need to run them in the Testing pane in VS Code. Before that, make sure to build the project where your test is located:

1. Ensure that you are in Explorer.
2. Expand the Solution Explorer 
3. Find the project that your test is located in.
4. Right click and select build.

<img width="585" alt="Pasted Graphic 2" src="https://github.com/user-attachments/assets/4f3883d9-708d-4362-a094-8d3db9d84d47">

Now if you click on the Testing icon, you will see the test that you were working on. Click the play icon to launch your test:

<img width="526" alt="• GestureRecognizerUlTests(Android)" src="https://github.com/user-attachments/assets/dcf93c53-4af7-469b-9959-a93524706fe8">


## Running from the command line (you can replace ./build.ps1 by `dotnet cake`)
```
./build.ps1 --target=dotnet-buildtasks --configuration="Release" --workloads=global
```

Android
```
./build.ps1 --target=dotnet-samples --configuration="Release" --workloads=global --android --usenuget=false
./build.ps1 -Script eng/devices/android.cake --target=uitest --configuration="Release"
```

Windows
```
./build.ps1 --target=dotnet-samples --configuration="Release" --windows --verbosity=diagnostic --workloads=global --usenuget=false
./build.ps1 -Script eng/devices/windows.cake --target=uitest --device="windows10" --apiversion="10.0.20348" --configuration="Release"
```

iOS
```
./build.ps1 --target=dotnet-samples --configuration="Release" --workloads=global --ios --usenuget=false
./build.ps1 -Script eng/devices/ios.cake --target=uitest --device=ios-simulator-64 --apiversion="16.2" --configuration="Release"
```

Catalyst
```
./build.ps1 --target=dotnet-samples --configuration="Release" --catalyst --verbosity=diagnostic --workloads=global --usenuget=false
./build.ps1 -Script eng/devices/catalyst.cake --target=uitest --apiversion="10.13" --configuration="Release" --device=mac
```





## Running Xamarin.UITests on Compatibility Gallery

Android
```
./build.ps1 --target=dotnet-legacy-controlgallery --configuration="Release" --android --verbosity=diagnostic --workloads=global
./build.ps1 -Script eng/devices/android.cake --target=cg-uitest --project="/Users/ruimarinho/dotnet/maui/src/Compatibility/ControlGallery/test/Android.UITests/Compatibility.ControlGallery.Android.UITests.csproj" --appproject="/Users/ruimarinho/dotnet/maui/src/Compatibility/ControlGallery/src/Android/Compatibility.ControlGallery.Android.csproj" --configuration="Release"
```

iOS
```
dotnet cake eng/devices/ios.cake --target=cg-uitest --project="./maui/src/Compatibility/ControlGallery/test/iOS.UITests/Compatibility.ControlGallery.iOS.UITests.csproj" --appproject="./maui/src/Compatibility/ControlGallery/src/iOS/Compatibility.ControlGallery.iOS.csproj" --where="cat=FailsOnMauiiOS" --workloads=global
```
## Troubleshooting

### The local appium server has not been started
- Try starting `appium` from the command line to get a better error message
`node /usr/local/lib/node_modules/appium/build/lib/main.js`