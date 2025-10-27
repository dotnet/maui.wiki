# MAUI UI Testing Unified Guide

## Prerequisites and Setup

### Platform Requirements
To run tests on iOS or Catalyst, you need a Mac. To run tests on Windows, you need a Windows machine. Android tests can be run from either platform.

### Project Structure
The Controls project contains the following structure:
```
Controls
├── tests
│   ├── Controls.TestCases.HostApp (MAUI Sample app for automated UI tests)
│   ├── Controls.TestCases.Shared.Tests (MAUI library defining UI tests)
│   ├── Controls.TestCases.Android.Tests (Android-specific tests)
│   ├── Controls.TestCases.iOS.Tests (iOS-specific tests)
│   ├── Controls.TestCases.Mac.Tests (Mac-specific tests)
│   └── Controls.TestCases.WinUI.Tests (WinUI-specific tests)
```

Each platform has a specific UI tests library project where platform-specific tests can be added.

### Windows Setup

1. Run `dotnet tool restore` on the repository home directory
2. Enable Developer Mode in Windows Settings
3. Install LTS version of Node.js from https://nodejs.org
4. Install Windows App Driver from https://github.com/microsoft/WinAppDriver/releases/tag/v1.2.1
5. Verify `%USERPROFILE%\AppData\Roaming\npm` is in your PATH (may require machine restart)
6. Run: `dotnet build ./src/Provisioning/Provisioning.csproj -t:ProvisionAppium -p:SkipAppiumDoctor="true" -bl:"./artifacts/logs/provision-appium.binlog"`
   Note: Ignore "apkanalyzer.bat could NOT be found" error from appium-doctor

### Mac Setup

Run `dotnet tool restore` on the repository home directory, then choose one of the following options:

**Option 1: Direct Node.js Installation**
1. Install LTS version of Node.js from https://nodejs.org
2. Run: `dotnet build ./src/Provisioning/Provisioning.csproj -t:ProvisionAppium -p:SkipAppiumDoctor="true" -bl:"./artifacts/logs/provision-appium.binlog"`

**Option 2: Using Homebrew**
1. Run: `brew install node`
2. Run: `dotnet build ./src/Provisioning/Provisioning.csproj -t:ProvisionAppium -p:SkipAppiumDoctor="true" -bl:"./artifacts/logs/provision-appium.binlog"`

### Android Setup

Configure the `ANDROID_HOME` and `JAVA_HOME` environment variables so that Appium and android.cake can find them. Refer to https://developer.android.com/tools/variables for instructions. The Development guide at https://github.com/dotnet/maui/blob/main/.github/DEVELOPMENT.md contains instructions for setting these variables on Mac.

## Key Testing Principles

The following principles form the foundation of MAUI UI testing:

1. Inherit from _IssuesUITest for issue-specific tests
2. Use descriptive test and method names
3. Always include AutomationId on testable elements
4. Use appropriate wait strategies with WaitForElement
5. Leverage VerifyScreenshot() for visual validation
6. Add proper test categories
7. Write maintainable, readable test code

## File Structure and Organization

**HostApp/Issues/**: Contains the actual issue reproduction page
**Shared.Tests/Tests/Issues/**: Contains the UI test class
**Platform.Tests/snapshots/**: Contains expected screenshot results

## Essential Attributes

Every test requires the following attributes:
```csharp
[Issue(IssueTracker.Github, issueNumber, "description", PlatformAffected)]
[Test]
[Category(UITestCategories.ControlName)]
```

## Host App Structure

### Required Elements for Host App Pages

Host app pages should inherit from ContentPage or TestContentPage and must include the [Issue] attribute with tracker, number, description, and platform information. Use meaningful AutomationId properties on interactive elements. Keep the UI simple and focused on the specific issue being tested. For TestContentPage implementations, override the Init() method.

### Host App Example
```csharp
[Issue(IssueTracker.Github, 12345, "Button click issue", PlatformAffected.All)]
public class Issue12345 : TestContentPage
{
    protected override void Init()
    {
        Content = new StackLayout
        {
            Children = 
            {
                new Button 
                { 
                    Text = "Click Me", 
                    AutomationId = "TestButton"
                }
            }
        };
    }
}
```

## Test Class Structure

### Required Elements for Test Classes

Test classes must inherit from _IssuesUITest and include a constructor with TestDevice parameter passed to the base class. Override the Issue property to provide a descriptive string. Mark test methods with the [Test] attribute and include appropriate [Category] attributes.

### Key Methods

**Constructor**: Pass testDevice to base class
**Issue property**: Return descriptive string identifying the issue
**Test methods**: Focus on specific scenarios

### Test Class Example
```csharp
public class Issue12345 : _IssuesUITest
{
    public Issue12345(TestDevice testDevice) : base(testDevice) { }
    
    public override string Issue => "Button click issue";
    
    [Test]
    [Category(UITestCategories.Button)]
    public void ButtonClickTriggersExpectedBehavior()
    {
        App.WaitForElement("TestButton");
        App.Tap("TestButton");
        VerifyScreenshot();
    }
}
```

## Naming Conventions

### File Naming Standards

**Host App**: Issue{IssueNumber}.cs (e.g., Issue12345.cs)
**Test Class**: Issue{IssueNumber}.cs (same name, different folder)
**Screenshot**: {TestMethodName}.png

### Class Naming Standards

Both the host app class and test class should use Issue{IssueNumber} format, matching the filename.

### Test Method Naming

Use descriptive, action-based names that clearly indicate what the test validates.

**Good Examples:**
ButtonClickTriggersNavigation()
CollectionViewDisplaysItems()
EntryValidatesEmail()
ImageRespectsAspectRatio()
ModalPageShowsCorrectContent()

**Bad Examples:**
Test1()
ButtonTest()
TestIssue()
DoTest()

### AutomationId Naming

Use clear, descriptive identifiers that indicate the purpose of the element.

**Good Examples:**
"LoginButton"
"EmailEntry"
"ProductList"
"CloseModalButton"
"TestImage"

**Bad Examples:**
"btn1"
"test"
"element"
"item"

### Constants and Variables

Use descriptive names that explain purpose. Avoid abbreviations unless universally understood. Use PascalCase for constants and camelCase for local variables.

```csharp
const string LoginButtonId = "LoginButton";
var emailEntryText = "test@example.com";
var productCollection = App.WaitForElement("ProductList");
```

## Base Class Inheritance

### _IssuesUITest: For Issue Reproduction Tests

Use for GitHub issue reproductions. Provides App instance and common functionality. Handles platform-specific setup automatically.

### TestContentPage: For Host App Pages

Simpler than ContentPage for test scenarios. Override Init() instead of constructor. Better for test isolation.

### ContentPage: For Complex Scenarios

Use when you need full page lifecycle. Provides more control over initialization timing.

### Inheritance Hierarchy

_IssuesUITest handles platform detection, provides App property, manages common setup and teardown, and includes screenshot utilities.

TestContentPage provides simplified page creation with Init() override point, test-focused lifecycle, and better isolation.

### Constructor Pattern
```csharp
// Correct pattern: always pass TestDevice to base
public Issue12345(TestDevice testDevice) : base(testDevice) { }

// Required property override
public override string Issue => "Descriptive issue title";

// Standard test method pattern
[Test]
[Category(UITestCategories.ControlName)]
public void TestMethodName()
{
    // Test implementation
}
```

## Assertion Strategies

### VerifyScreenshot() - Primary Recommendation

VerifyScreenshot() is the most reliable cross-platform validation method. It catches visual regressions and works effectively for layout, styling, and content validation.

```csharp
App.WaitForElement("TestElement");
VerifyScreenshot();
```

### Element Existence Checks
```csharp
App.WaitForElement("ElementId"); // Implicit assertion
```

### Element State Validation
```csharp
var element = App.WaitForElement("Button");
Assert.IsTrue(element.IsEnabled());
```

### Text Content Verification
```csharp
var label = App.WaitForElement("StatusLabel");
var text = label.GetText();
Assert.AreEqual("Expected Text", text);
```

### Best Practices for Assertions

**Do:**
* Use `VerifyScreenshot()` as primary validation. 
* Wait for elements before asserting. 
* Use descriptive assertion messages. 
* Test one concept per test method. 
* Validate both positive and negative cases.

**Don't:**
* Assert immediately without waiting. 
* Use `Thread.Sleep()` instead of proper waits. 
* Test multiple unrelated concepts in one test. 
* Skip assertions (tests should validate something). 
* Rely solely on element existence without visual validation.

## Wait Strategies

### WaitForElement - Primary Wait Method

WaitForElement is the most commonly used wait strategy. It repeatedly queries until the element appears or timeout occurs.

```csharp
App.WaitForElement("ButtonId");
App.WaitForElement("ButtonId", "Button not found", timeout: TimeSpan.FromSeconds(10));
```

### WaitForNoElement - Negative Wait

Use when verifying an element has disappeared.

```csharp
App.WaitForNoElement("LoadingSpinner");
App.WaitForNoElement("ErrorMessage", timeout: TimeSpan.FromSeconds(5));
```

### WaitFor - Custom Condition Wait

Use for complex conditions that can't be expressed as simple element queries.

```csharp
App.WaitFor(() => 
{
    var element = App.Query("Counter").FirstOrDefault();
    return element != null && element.Text == "10";
}, "Counter did not reach 10");
```

### QueryUntilPresent - Polling Wait

Repeatedly executes a query until it returns a non-empty value.

```csharp
App.QueryUntilPresent(() => App.WaitForElement("success"), retryCount: 10, delayInMs: 2000);
```

### Wait Strategy Best Practices

**Do:**
* Always wait before interacting with elements. 
* Use appropriate timeout values for your scenarios. 
* Add descriptive timeout messages. 
* Use WaitForElement as the default strategy. 
* Chain waits for sequential UI updates.

**Don't:**
* Use `Thread.Sleep()` for timing (it's not reliable). 
* Wait for fixed durations instead of conditions. 
* Ignore timeout exceptions without investigation. 
* Use excessively long timeout values. 
* Wait unnecessarily when elements are already present.

### Common Wait Patterns

**Pattern 1: Wait Before Interaction**
```csharp
App.WaitForElement("Button");
App.Tap("Button");
```

**Pattern 2: Wait After Action**
```csharp
App.Tap("SubmitButton");
App.WaitForElement("SuccessMessage");
```

**Pattern 3: Wait for State Change**
```csharp
App.Tap("ToggleButton");
App.WaitFor(() => 
{
    var element = App.Query("ToggleButton").FirstOrDefault();
    return element?.Text == "On";
});
```

**Pattern 4: Complex Sequence**
```csharp
App.WaitForElement("InitialPage");
App.Tap("NavigateButton");
App.WaitForNoElement("InitialPage");
App.WaitForElement("SecondPage");
```

## Test Categories

### Available Categories

* **UITestCategories.Button**: Button-related tests
* **UITestCategories.CollectionView**: CollectionView tests
* **UITestCategories.Entry**: Entry control tests
* **UITestCategories.Label**: Label control tests
* **UITestCategories.Layout**: Layout-related tests
* **UITestCategories.Navigation**: Navigation tests
* **UITestCategories.Performance**: Performance-focused tests
* **UITestCategories.TabbedPage**: TabbedPage tests
* **UITestCategories.WebView**: WebView tests

### Category Application

Apply categories that match the primary control being tested. For tests involving multiple controls, use the most relevant category. Add multiple categories only when the test explicitly validates multiple control types.

```csharp
[Test]
[Category(UITestCategories.Button)]
[Category(UITestCategories.Navigation)]
public void ButtonNavigatesToNewPage()
{
    // Test implementation
}
```

## AutomationId Guidelines

### AutomationId Purpose

AutomationId serves as the primary mechanism for identifying UI elements in tests. It provides a stable, platform-independent way to locate elements. Every interactive element that needs to be tested should have an AutomationId.

### Setting AutomationId

**XAML:**
```xml
<Button Text="Click Me" AutomationId="TestButton" />
<Entry Placeholder="Email" AutomationId="EmailEntry" />
```

**Code:**
```csharp
var button = new Button 
{ 
    Text = "Click Me", 
    AutomationId = "TestButton" 
};
```

### AutomationId Best Practices

**Do:**
* Always set AutomationId on testable elements. 
* Use descriptive, meaningful identifiers. 
* Keep IDs consistent across test runs. 
* Use unique IDs within the same view. 
* Document complex ID schemes.

**Don't:**
* Use generic IDs like "button1" or "test". 
* Reuse the same ID for different elements. 
* Include spaces or special characters. 
* Change IDs between test runs. 
* Rely on Text property for identification.

## Testing Patterns and Anti-Patterns

### Recommended Patterns

**Pattern: Arrange-Act-Assert Structure**
```csharp
[Test]
public void ButtonClickUpdatesLabel()
{
    // Arrange
    App.WaitForElement("TestButton");
    
    // Act
    App.Tap("TestButton");
    
    // Assert
    VerifyScreenshot();
}
```

**Pattern: Page Object Helpers**
```csharp
private void NavigateToSettings()
{
    App.WaitForElement("MenuButton");
    App.Tap("MenuButton");
    App.WaitForElement("SettingsOption");
    App.Tap("SettingsOption");
}

[Test]
public void SettingsPageDisplaysCorrectly()
{
    NavigateToSettings();
    VerifyScreenshot();
}
```

**Pattern: Data-Driven Tests**
```csharp
[TestCase("portrait")]
[TestCase("landscape")]
public void LayoutWorksInOrientation(string orientation)
{
    if (orientation == "landscape")
        App.SetOrientationLandscape();
    else
        App.SetOrientationPortrait();
        
    App.WaitForElement("ContentView");
    VerifyScreenshot($"Layout_{orientation}");
}
```

### Anti-Patterns to Avoid

**Anti-Pattern: Hard-Coded Delays**
```csharp
// Bad
App.Tap("Button");
Thread.Sleep(2000); // Don't do this
VerifyScreenshot();

// Good
App.Tap("Button");
App.WaitForElement("ResultLabel");
VerifyScreenshot();
```

**Anti-Pattern: Testing Multiple Concerns**
```csharp
// Bad - tests too many things
[Test]
public void TestEverything()
{
    App.Tap("Button1");
    VerifyScreenshot();
    App.Tap("Button2");
    VerifyScreenshot();
    App.EnterText("Entry", "text");
    VerifyScreenshot();
}

// Good - focused tests
[Test]
public void Button1TriggersExpectedBehavior()
{
    App.Tap("Button1");
    VerifyScreenshot();
}

[Test]
public void Button2TriggersExpectedBehavior()
{
    App.Tap("Button2");
    VerifyScreenshot();
}
```

**Anti-Pattern: Fragile Element Selection**
```csharp
// Bad - relying on text that might change
App.Tap("Click Me");

// Good - using stable AutomationId
App.Tap("SubmitButton");
```

## Performance Guidelines

### Performance Testing Principles

* Focus on UI responsiveness rather than absolute timing. 
* Test with realistic data volumes. 
* Measure relative performance between test runs. 
* Identify performance regressions early.

### Performance Test Example
```csharp
[Test]
[Category(UITestCategories.Performance)]
public void LargeDataSetLoadsQuickly()
{
    App.WaitForElement("LoadDataButton");
    App.Tap("LoadDataButton");
    
    // Verify UI remains responsive
    App.WaitForElement("DataList", timeout: TimeSpan.FromSeconds(5));
    VerifyScreenshot();
}
```

### Optimization Strategies

* Minimize unnecessary waits. 
* Reuse app instances when possible. 
* Keep test data sets reasonable but realistic. 
* Use categories to separate performance tests. 
* Profile tests to identify bottlenecks.

## Debugging Guidelines

### Common Issues and Solutions

**Issue: Element Not Found**
Solution: Verify AutomationId is set correctly. Check if element is actually visible on screen. Increase timeout if element takes time to appear. Use App.Screenshot() to see current state.

**Issue: Test Flakiness**
Solution: Replace Thread.Sleep with proper waits. Increase timeout values if needed. Verify test isolation (tests don't depend on each other). Check for race conditions in app code.

**Issue: Screenshot Mismatch**
Solution: Run test locally to update baseline screenshot. Check for platform-specific rendering differences. Verify test runs in consistent environment. Look for animation timing issues.

### Debugging Techniques

Use App.Screenshot("debug") to capture intermediate states. Add Console.WriteLine for test flow visibility. Run tests individually to isolate failures. Check test logs for timeout and exception messages. Verify app is in expected state before assertions.

## Available API Methods

### Core Interaction Methods

**Tap**: Performs a tap or touch gesture on the matched element.
```csharp
App.Tap("AutomationId");
```

**TapCoordinates**: Performs a tap or touch gesture on given coordinates.
```csharp
App.TapCoordinates(100, 100);
```

**EnterText**: Types text into the matched element.
```csharp
App.EnterText("EmailEntry", "test@example.com");
```

**ClearText**: Clears the text from the matched element.
```csharp
App.ClearText("EmailEntry");
```

**DismissKeyboard**: Dismisses the keyboard if it is visible.
```csharp
App.DismissKeyboard();
```

**PressEnter**: Presses the enter key in the app.
```csharp
App.PressEnter();
```

### Wait Methods

**WaitForElement**: Wait repeatedly until a matching element is found. Throws TimeoutException if not found within time limit.
```csharp
App.WaitForElement("AutomationId");
```

**WaitForNoElement**: Wait repeatedly until a matching element is no longer found. Throws TimeoutException if element is still visible at end of time limit.
```csharp
App.WaitForNoElement("Selected: Item 1");
```

**WaitFor**: Generic wait function that repeatedly calls the predicate function until it returns true.
```csharp
App.WaitFor(() => condition, "Timed out waiting...");
```

**QueryUntilPresent**: Repeatedly executes a query until it returns a non-empty value or the specified retry count is reached.
```csharp
App.QueryUntilPresent(() => App.WaitForElement("success"), retryCount: 10, delayInMs: 2000);
```

**QueryUntilNotPresent**: Repeatedly executes a query until it returns a null value or the specified retry count is reached.
```csharp
App.QueryUntilNotPresent(() => condition, retryCount: 10, delayInMs: 2000);
```

### Gesture Methods

**LongPress**: Performs a long mouse click on the matched element.
```csharp
App.LongPress("AutomationId");
```

**TouchAndHold**: Performs a continuous touch gesture on the matched element.
```csharp
App.TouchAndHold("AutomationId");
```

**TouchAndHoldCoordinates**: Performs a continuous touch gesture on given coordinates.
```csharp
App.TouchAndHoldCoordinates(100, 100);
```

**SwipeLeftToRight**: Performs a left to right swipe gesture on the matching element.
```csharp
App.SwipeLeftToRight();
```

**SwipeRightToLeft**: Performs a right to left swipe gesture on the matching element.
```csharp
App.SwipeRightToLeft();
```

**Pan**: Performs a pan gesture between 2 points.
```csharp
App.Pan(0, 0, 100, 100);
```

### Scroll Methods

**ScrollDown**: Scrolls down on the first element matching query.
```csharp
App.ScrollDown("CollectionView", ScrollStrategy.Gesture, 0.5);
```

**ScrollUp**: Scrolls up on the first element matching query.
```csharp
App.ScrollUp("CollectionView", ScrollStrategy.Gesture, 0.5);
```

**ScrollTo**: Scroll until an element that matches the toMarked is shown on the screen.
```csharp
App.ScrollTo("Item10", true);
```

### Pinch and Zoom Methods

**PinchToZoomIn**: Performs a pinch gesture on the matched element to zoom the view in.
```csharp
App.PinchToZoomIn("AutomationId");
```

**PinchToZoomInCoordinates**: Performs a pinch gesture to zoom the view in on given coordinates.
```csharp
App.PinchToZoomInCoordinates(100, 100);
```

**PinchToZoomOut**: Performs a pinch gesture on the matched element to zoom the view out.
```csharp
App.PinchToZoomOut("AutomationId");
```

**PinchToZoomOutCoordinates**: Performs a pinch gesture to zoom the view out on given coordinates.
```csharp
App.PinchToZoomOutCoordinates(100, 100);
```

### Control-Specific Methods

**SetSliderValue**: Sets the value of a slider element that matches marked.
```csharp
App.SetSliderValue("AutomationId", 4);
```

**IncreaseStepper**: Increases the value of a Stepper control.
```csharp
App.IncreaseStepper("AutomationId");
```

**DecreaseStepper**: Decreases the value of a Stepper control.
```csharp
App.DecreaseStepper("AutomationId");
```

### Device Methods

**SetOrientationLandscape**: Changes the device orientation to landscape mode.
```csharp
App.SetOrientationLandscape();
```

**SetOrientationPortrait**: Changes the device orientation to portrait mode.
```csharp
App.SetOrientationPortrait();
```

**Lock**: Lock the screen. Only available on Android and iOS.
```csharp
App.Lock();
```

**Unlock**: Unlock the screen. Only available on Android and iOS.
```csharp
App.Unlock();
```

**PressVolumeDown**: Presses the volume down button on the device.
```csharp
App.PressVolumeDown();
```

**PressVolumeUp**: Presses the volume up button on the device.
```csharp
App.PressVolumeUp();
```

**Shake**: Simulate the device shaking. Only available on iOS.
```csharp
App.Shake();
```

### Theme Methods

**SetLightMode**: Sets light device theme.
```csharp
App.SetLightMode();
```

**SetDarkMode**: Sets dark device theme.
```csharp
App.SetDarkMode();
```

### Recording and Screenshot Methods

**Screenshot**: Takes a screenshot of the app in its current state.
```csharp
App.Screenshot("Sample");
```

**VerifyScreenshot**: Takes a screenshot and compares it pixel by pixel with a reference one using the specified name or the test name.
```csharp
VerifyScreenshot();
```

**StartRecording**: Start recording screen. Only available on Android, iOS, and Windows.
```csharp
App.StartRecording();
```

**StopRecording**: Stop recording screen. Only available on Android, iOS, and Windows.
```csharp
App.StopRecording();
```

### Android-Specific Methods

**ToggleWifi**: Switch the state of the wifi service. Only available on Android.
```csharp
App.ToggleWifi();
```

**ToggleAirplane**: Toggle airplane mode on device. Only available on Android.
```csharp
App.ToggleAirplane();
```

## Basic Test Template

### Simple Host App Page
```csharp
using Microsoft.Maui.Controls;
using Microsoft.Maui.Controls.Xaml;

namespace Microsoft.Maui.TestCases.Tests.Issues;

[Issue(IssueTracker.Github, 12345, "Button click does not work", PlatformAffected.All)]
public class Issue12345 : TestContentPage
{
    protected override void Init()
    {
        Content = new StackLayout
        {
            Children =
            {
                new Label 
                { 
                    Text = "Test Label",
                    AutomationId = "TestLabel"
                },
                new Button
                {
                    Text = "Click Me",
                    AutomationId = "TestButton",
                    Clicked = (s, e) =>
                    {
                        ((Label)((StackLayout)Content).Children[0]).Text = "Button Clicked!";
                    }
                }
            }
        };
    }
}
```

### Simple Test Class
```csharp
using NUnit.Framework;
using UITest.Appium;
using UITest.Core;

namespace Microsoft.Maui.TestCases.Tests.Issues;

public class Issue12345 : _IssuesUITest
{
    public Issue12345(TestDevice testDevice) : base(testDevice) { }
    
    public override string Issue => "Button click does not work";

    [Test]
    [Category(UITestCategories.Button)]
    public void ButtonClickUpdatesLabel()
    {
        App.WaitForElement("TestButton");
        App.Tap("TestButton");
        VerifyScreenshot();
    }
}
```

## Complex Test Template

### Advanced Host App with Multiple Features
```csharp
using System.Collections.ObjectModel;
using Microsoft.Maui.Controls;

namespace Microsoft.Maui.TestCases.Tests.Issues;

[Issue(IssueTracker.Github, 54321, "CollectionView selection issues", PlatformAffected.All)]
public class Issue54321 : ContentPage
{
    public ObservableCollection<TestItem> Items { get; set; }
    
    public Issue54321()
    {
        Items = new ObservableCollection<TestItem>
        {
            new TestItem { Name = "Item 1" },
            new TestItem { Name = "Item 2" },
            new TestItem { Name = "Item 3" }
        };
        
        var collectionView = new CollectionView
        {
            AutomationId = "TestCollectionView",
            SelectionMode = SelectionMode.Multiple,
            ItemsSource = Items,
            ItemTemplate = new DataTemplate(() =>
            {
                var grid = new Grid
                {
                    ColumnDefinitions = 
                    {
                        new ColumnDefinition { Width = GridLength.Star },
                        new ColumnDefinition { Width = GridLength.Auto }
                    }
                };
                
                var label = new Label();
                label.SetBinding(Label.TextProperty, "Name");
                Grid.SetColumn(label, 0);
                
                var button = new Button 
                { 
                    Text = "Action",
                    AutomationId = "ItemActionButton"
                };
                Grid.SetColumn(button, 1);
                
                grid.Children.Add(label);
                grid.Children.Add(button);
                
                return grid;
            })
        };
        
        var refreshView = new RefreshView
        {
            AutomationId = "RefreshView",
            Content = collectionView
        };
        
        Content = new StackLayout
        {
            Children =
            {
                new Label 
                { 
                    Text = "Complex Test Scenario",
                    AutomationId = "HeaderLabel"
                },
                new Button
                {
                    Text = "Add Item",
                    AutomationId = "AddItemButton",
                    Command = new Command(() => 
                    {
                        Items.Add(new TestItem { Name = $"Item {Items.Count + 1}" });
                    })
                },
                new Button
                {
                    Text = "Clear Selection",
                    AutomationId = "ClearSelectionButton",
                    Command = new Command(() => 
                    {
                        collectionView.SelectedItems?.Clear();
                    })
                },
                refreshView
            }
        };
    }
    
    public class TestItem
    {
        public string Name { get; set; }
        public bool IsSelected { get; set; }
    }
}
```

### Advanced Test Class with Multiple Patterns
```csharp
using NUnit.Framework;
using UITest.Appium;
using UITest.Core;

namespace Microsoft.Maui.TestCases.Tests.Issues;

public class Issue54321 : _IssuesUITest
{
    public Issue54321(TestDevice testDevice) : base(testDevice) { }
    
    public override string Issue => "CollectionView with complex interactions";

    [Test]
    [Category(UITestCategories.CollectionView)]
    public void CollectionViewDisplaysItemsCorrectly()
    {
        App.WaitForElement("TestCollectionView");
        App.WaitForElement("HeaderLabel");
        VerifyScreenshot();
    }
    
    [Test]
    [Category(UITestCategories.CollectionView)]
    public void AddItemIncreasesCollectionCount()
    {
        App.WaitForElement("AddItemButton");
        App.Tap("AddItemButton");
        App.Tap("AddItemButton");
        VerifyScreenshot();
    }
    
    [Test]
    [Category(UITestCategories.CollectionView)]
    public void SelectionCanBeCleared()
    {
        App.WaitForElement("TestCollectionView");
        SelectMultipleItems();
        App.Tap("ClearSelectionButton");
        VerifyScreenshot();
    }
    
    [Test]
    [Category(UITestCategories.CollectionView)]
    public void RefreshViewWorksCorrectly()
    {
        App.WaitForElement("RefreshView");
        App.SwipeDown("RefreshView");
        App.WaitForElement("TestCollectionView");
        VerifyScreenshot();
    }
    
    [Test]
    [Category(UITestCategories.Button)]
    public void ItemActionButtonsAreClickable()
    {
        App.WaitForElement("ItemActionButton");
        App.Tap("ItemActionButton");
        VerifyScreenshot();
    }
    
    private void SelectMultipleItems()
    {
        App.WaitForElement("TestCollectionView");
        var testDevice = App.GetTestDevice();
        
        if (testDevice == TestDevice.Android)
        {
            App.LongPress("Item 1");
            App.Tap("Item 2");
        }
        else
        {
            App.Tap("Item 1");
            App.Tap("Item 2");
        }
    }
    
    [Test]
    [Category(UITestCategories.CollectionView)]
    [TestCase("portrait")]
    [TestCase("landscape")]
    public void CollectionViewWorksInBothOrientations(string orientation)
    {
        App.WaitForElement("TestCollectionView");
        
        if (orientation == "landscape")
            App.SetOrientationLandscape();
        else
            App.SetOrientationPortrait();
            
        App.WaitForElement("TestCollectionView");
        VerifyScreenshot($"CollectionView_{orientation}");
    }
    
    [Test]
    [Category(UITestCategories.Performance)]
    public void LargeDataSetPerformance()
    {
        App.WaitForElement("AddItemButton");
        
        for (int i = 0; i < 20; i++)
        {
            App.Tap("AddItemButton");
        }
        
        App.WaitForElement("TestCollectionView");
        VerifyScreenshot();
    }
}
```

## Advanced Patterns

### Platform-Specific Logic
Handle platform differences explicitly in tests.
```csharp
private void HandlePlatformSpecificBehavior()
{
    var testDevice = App.GetTestDevice();
    
    switch (testDevice)
    {
        case TestDevice.Android:
            // Android-specific interaction
            break;
        case TestDevice.iOS:
            // iOS-specific interaction
            break;
    }
}
```

### Custom Screenshot Naming
Create different expected screenshots per scenario for parameterized tests.
```csharp
VerifyScreenshot($"CollectionView_{orientation}");
```

## Troubleshooting

### The Local Appium Server Has Not Been Started

Try starting `appium` from the command line to get a better error message:
```
node /usr/local/lib/node_modules/appium/build/lib/main.js
```

This will provide detailed information about what might be preventing Appium from starting correctly.