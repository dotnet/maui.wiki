Requisites:

- For Windows - Make sure DeveloperMode is turned on
- Install nodejs 
   - Windows https://nodejs.org/dist/v18.13.0/node-v18.13.0-x64.msi 
   - mac https://nodejs.org/dist/v18.16.0/node-v18.16.0.pkg
- Validate you have on your path %USERPROFILE%\AppData\Roaming\npm 
- On Windows machine install Windows App Driver from https://github.com/microsoft/WinAppDriver/releases/tag/v1.2.1 
- To install Appium run the following as Administrator https://github.com/dotnet/maui/tree/main/eng/scripts/appium-install.ps1
- Make sure you have the default image for the android emulator, by default it will need Google Apis Playstore, API 30, x86
- If you want to use other image you can specify the `--device` argument where you can use something like `--device="android-emulator-64_33"` where the 64 is for using image x86_x64 and 33 is for the api level

### Running from the command line (you can replace ./build.ps1 by `dotnet cake`)
```
./build.ps1 --target=dotnet-buildtasks --configuration="Release" --workloads=global
```

Android
```
./build.ps1 --target=dotnet-samples --configuration="Release" --workloads=global --android --usenuget=false
./build.ps1 -Script eng/devices/android.cake --target=uitest --project="/Users/ruimarinho/dotnet/maui/src/Controls/tests/UITests/Controls.AppiumTests.csproj" --appproject="/Users/ruimarinho/dotnet/maui/src/Controls/samples/Controls.Sample.UITests/Controls.Sample.UITests.csproj" --device="android-emulator-32_30" --apiversion="30" --configuration="Release"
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

### Running from the IDE

- Deploy the app Control.Sample.UITests to your simulator, device or on your desktop.
- Build the Controls.AppiumTests.csproj so the tests show up on the Test Explorer
- Run the tests