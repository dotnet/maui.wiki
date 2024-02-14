It is often extremely helpful to attach "_binary logs_" to an issue which you have collected from your project.  These binary logs (also known as a `binlog`) contain useful build output information in a format which is much easier to analyze with a tool such as [MSBuild Binary and Structure Log Viewer](https://msbuildlog.com/).

If you are asked to provide these types of logs, you should also consider if it's more appropriate to capture them from a command line build (which is preferred, if you are able to reproduce your issue that way), or from Visual Studio (if you're unable to produce the same issues from a command line build).

Here are the steps for either scenario:


# Binary Logs from CLI / Command Line

Any `dotnet build` command can have the `-bl` flag appended to the command to capture the output to a `.binlog` file which by default is called `msbuild.binlog` and is created in your current working directory where you issued the build command from.  More binary log into and command options can be found in the [MSBuild Binary Log Docs](https://github.com/dotnet/msbuild/blob/main/documentation/wiki/Binary-Log.md).

eg: `dotnet build MauiApp1.csproj -bl`

# Binary Logs from Visual Studio

1. Under Visual Studio's `Tools > Options`, in the `Projects and Solutions > Build And Run` section, ensure that **MSBuild project build log file verbosity** is set to `Diagnostic`
![image](https://github.com/dotnet/maui/assets/271950/ff427bcf-718b-45f1-b94e-4610753d8727)

2. In Visual Studio's `Extensions > Manage Extensions...` Browse for, and install `Project System Tools 2022`
![image](https://github.com/dotnet/maui/assets/271950/fca55360-cdd7-46b0-a173-6039be7b6bcb)
> You will need to close Visual Studio and finish installing the extension before using it

3. In Visual Studio's `View > Other Windows > Build Logging`, click the "Play" button to start recording build logs:
![image](https://github.com/dotnet/maui/assets/271950/9fd6ea2e-3fd6-4cd3-9f32-7d3570876ac0)

4. Run the step(s) / build command(s) to reproduce your issue - you should see a number of entries start to appear in the Build Logging pane.
![image](https://github.com/dotnet/maui/assets/271950/5f5ff8d3-07b7-4a62-a40a-3267e1463c0e)

5. Select all of the entries, and right click and select `Save Logs...` which will prompt you to select a folder to save them to.

6. Create a zip archive of the logs which were exported and attach those to your issue