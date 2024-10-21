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

## Writing Tests
https://github.com/dotnet/maui/blob/main/docs/design/UITesting.md

## Running Tests

### Windows prerequisites
- make sure a `dotnet tool restore` on the repo home
- Make sure Developer Mode is turned on in Windows Settings
- Install LTS version of nodejs https://nodejs.org
- Install Windows App Driver from https://github.com/microsoft/WinAppDriver/releases/tag/v1.2.1 
- Validate you have on your path %USERPROFILE%\AppData\Roaming\npm
    - Note: you may need to restart your machine for this to take effect
- dotnet pwsh .\eng\scripts\appium-install.ps1
    - Ignore "apkanalyzer.bat could NOT be found" error from appium-doctor

### Mac prerequisites

- make sure to run `dotnet tool restore` on the repo home

#### Option 1
- Install LTS version of nodejs https://nodejs.org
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

## Running from an IDE

### Launch the host app

Build and run the host app. For Android & iOS, the proper emulator/simulator image is launched.

Android:
```
./build.ps1 -Script eng/devices/android.cake --target=uitest-build
./build.ps1 -Script eng/devices/android.cake --target=uitest-prepare
```

iOS:
```
./build.ps1 -Script eng/devices/ios.cake --target=uitest-build
./build.ps1 -Script eng/devices/ios.cake --target=uitest-prepare
```

Windows: Launch `Controls.TestCases.HostApp` from the IDE

Catalyst: Launch `Controls.TestCases.HostApp` from the IDE

### Running from Visual Studio

- Build the `Controls.AppiumTests.csproj` so the tests show up on the Test Explorer
- Run the tests

### Running from Visual Studio Code (requires C# Dev Kit with .NET MAUI Extension installed)
- If you don't have your development environment already setup, please consult the [development guide](https://github.com/dotnet/maui/blob/main/.github/DEVELOPMENT.md).
- For Windows & Catalyst, you'll want to deploy the host app first. Go to the Run and Debug window and select the correct project:
 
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

Android
```
./build.ps1 -Script eng/devices/android.cake --target=uitest-build
./build.ps1 -Script eng/devices/android.cake --target=uitest
```

iOS
```
./build.ps1 -Script eng/devices/ios.cake --target=uitest-build
./build.ps1 -Script eng/devices/ios.cake --target=uitest
```

Windows
```
./build.ps1 -Script eng/devices/windows.cake --target=uitest-build
./build.ps1 -Script eng/devices/windows.cake --target=uitest
```

Catalyst
```
./build.ps1 -Script eng/devices/catalyst.cake --target=dotnet-samples --catalyst --verbosity=diagnostic --usenuget=false
./build.ps1 -Script eng/devices/catalyst.cake --target=uitest --apiversion="10.13" --configuration="Release" --device=mac
```

### Additional Parameters

#### Filter by specific tests

[You can pass any of the filters that are compatible with `dotnet test`](https://learn.microsoft.com/dotnet/core/testing/selective-unit-tests?pivots=mstest)
```
dotnet cake eng/devices/android.cake --target=uitest --test-filter="TestCategory=Border"
```

## Troubleshooting

### The local appium server has not been started
- Try starting `appium` from the command line to get a better error message
`node /usr/local/lib/node_modules/appium/build/lib/main.js`