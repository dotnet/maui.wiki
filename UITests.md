## Prerequisites

To run the tests on iOS or Catalyst, you'll need a Mac. To run the tests on Windows, you'll need a Windows machine. Android tests can be run from either platform.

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

Ensure that you have the Android API 30 SDK installed, with the emulator image for Play store on x86/x64. By default, the tests use that. See screenshot below. If you want to use another image you can specify the `--device` argument, with something like `--device="android-emulator-64_33"` where the 64 means image x86_x64 and 33 indicates the API level.

![image](https://github.com/dotnet/maui/assets/245892/155cfc0e-1cde-4773-a08c-680468b42ed5)

## Running from the command line (you can replace ./build.ps1 by `dotnet cake`)
```
./build.ps1 --target=dotnet-buildtasks --configuration="Release" --workloads=global
```

Android
```
./build.ps1 --target=dotnet-samples --configuration="Release" --workloads=global --android --usenuget=false
./build.ps1 -Script eng/devices/android.cake --target=uitest --project="/Users/ruimarinho/dotnet/maui/src/Controls/tests/UITests/Controls.AppiumTests.csproj" --appproject="/Users/ruimarinho/dotnet/maui/src/Controls/samples/Controls.Sample.UITests/Controls.Sample.UITests.csproj" --configuration="Release"
```

Windows
```
./build.ps1 --target=dotnet-samples --configuration="Release" --windows --verbosity=diagnostic --workloads=global --usenuget=false
./build.ps1 -Script eng/devices/windows.cake --target=uitest --project="/Users/ruimarinho/dotnet/maui/src/Controls/tests/UITests/Controls.AppiumTests.csproj" --appproject="/Users/ruimarinho/dotnet/maui/src/Controls/samples/Controls.Sample.UITests/Controls.Sample.UITests.csproj" --device="windows10" --apiversion="10.0.20348" --configuration="Release"
```

iOS
```
./build.ps1 --target=dotnet-samples --configuration="Release" --workloads=global --ios --usenuget=false
./build.ps1 -Script  eng/devices/ios.cake --target=uitest --project="/Users/ruimarinho/dotnet/maui/src/Controls/tests/UITests/Controls.AppiumTests.csproj" --appproject="/Users/ruimarinho/dotnet/maui/src/Controls/samples/Controls.Sample.UITests/Controls.Sample.UITests.csproj" --device=ios-simulator-64 --apiversion="16.2" --configuration="Release"
```

Catalyst
```
./build.ps1 --target=dotnet-samples --configuration="Release" --catalyst --verbosity=diagnostic --workloads=global --usenuget=false
./build.ps1 -Script eng/devices/catalyst.cake --target=uitest --project="/Users/ruimarinho/dotnet/maui/src/Controls/tests/UITests/Controls.AppiumTests.csproj" --appproject="/Users/ruimarinho/dotnet/maui/src/Controls/samples/Controls.Sample.UITests/Controls.Sample.UITests.csproj" --apiversion="10.13" --configuration="Release" --device=mac
```

## Running from the IDE

- Deploy the app Control.Sample.UITests to your simulator, device or on your desktop.
- Build the Controls.AppiumTests.csproj so the tests show up on the Test Explorer
- Run the tests


## Running Xamarin.UITests on Compatibility Gallery

Android
```
./build.ps1 --target=dotnet-legacy-controlgallery --configuration="Release" --android --verbosity=diagnostic --workloads=global
./build.ps1 -Script eng/devices/android.cake --target=cg-uitest --project="/Users/ruimarinho/dotnet/maui/src/Compatibility/ControlGallery/test/Android.UITests/Compatibility.ControlGallery.Android.UITests.csproj" --appproject="/Users/ruimarinho/dotnet/maui/src/Compatibility/ControlGallery/src/Android/Compatibility.ControlGallery.Android.csproj" --configuration="Release"
```

## Troubleshooting

### The local appium server has not been started
- Try starting `appium` from the command line to get a better error message
`node /usr/local/lib/node_modules/appium/build/lib/main.js`