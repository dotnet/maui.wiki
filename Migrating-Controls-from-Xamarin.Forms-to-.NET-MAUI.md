Xamarin.Forms is evolving into .NET MAUI, a cross-platform framework for Android, iOS, macOS and Windows. Migrating code from Xamarin.Forms to .NET MAUI in a simple and smooth way is extremely important.

In this article we are going to learn and understand the necessary changes to migrate a custom control from a Xamarin.Forms app to a .NET MAUI app!

> Note: [.NET Upgrade Assistant][1] support is coming soon to move your existing Xamarin.Forms codebase to .NET 6 and .NET MAUI. This article is specifically about updating the architecture of your custom controls, which the Upgrade Assistant won't do.

## .NET MAUI Architecture

The new handler architecture in .NET MAUI removes view wrapping, thus reducing the number of UI controls needed to render a view. It also fundamentally decouples the platform controls from the framework itself.

In Xamarin.Forms, each renderer has a reference to the cross-platform element and often relies on `INotifyPropertyChanged` to properly work. Rather than using these renderers, .NET MAUI introduces a new pattern called a Handler.

With Handlers, the relationship between the framework and the platform is now inverted; the platform control only needs to handle the needs of the framework. Not only is this more efficient, but it is much easier to extend or override when needed. Gone are the days of needing to create Custom Renderers or Effects. The new architecture also makes the platform handlers much more suitable for reuse by other frameworks such as Fabulous, and experiments like Comet.

![Evolve Architecture][2]

## From Renderers to Handlers

Upgrading to .NET MAUI Handlers:

*   Requires time for code conversion
*   Improves performance over Custom Renderers 
    *   Every Handler is equivalent to a Fast Renderer
*   Allows for more extensibility options

Keeping Custom Renderers:

*   Does not require code changes, other than registering the renderer in your .NET MAUI app.
*   Does not take advantage of any of the handler improvements (performance, extensibility, etc.)

### Xamarin.Forms Custom Renderers

Let's remember how to create Custom Renderers in Xamarin.Forms.

Every Xamarin.Forms control has an accompanying renderer for each platform that creates an instance of a native control. The process for creating a renderer is as follows:

1.  Create a Xamarin.Forms custom control
2.  Consume the custom control from Xamarin.Forms
3.  Create the custom renderer for the control on each platform

![Custom Renderer][3]

A custom control can be created by subclassing the `View` class:

<pre><code class="language-csharp">public class CustomEntry : View
{

}</code></pre>

The `CustomEntry` control is created in the .NET Standard library project and is simply a control to capture text. To customize the appearance and behavior of the control we can add BindableProperties and events:

<pre><code class="language-csharp">public class CustomEntry : View</code>
{ 
    public static readonly BindableProperty TextProperty = BindableProperty.Create(nameof(Text), typeof(string), typeof(Entry), string.Empty);

    public string Text
    {
        get =&gt; (string)GetValue(TextProperty);
        set =&gt; SetValue(TextProperty, value);
    }
}</pre>

The `CustomEntry` control can be referenced in XAML in the .NET Standard library project by declaring a namespace for its location and using the namespace prefix on the control element:

<pre><code class="language-csharp">&lt;ContentPage ...
    xmlns:local="clr-namespace:CustomRenderer;assembly=CustomRenderer"
    ...&gt;
    ...
    &lt;local:CustomEntry Text="In Shared Code" /&gt;
    ...
&lt;/ContentPage&gt;</code></pre>

The process for creating the custom renderer class is as follows:

1.  In the iOS or Android project, create a subclass of the `ViewRenderer` class that renders the native control.
2.  In the Custom Renderer class override the `OnElementChanged` method that renders the native control and write logic to customize the control.
3.  Override the `OnElementPropertyChanged` method that responds to any `BindableProperty` change.
4.  Add the `ExportRenderer` attribute to the custom renderer class to specify that it will be used to render the Xamarin.Forms control.

### Example

In the iOS or Android project, create a subclass of the `ViewRenderer` class that renders the native control:

<pre><code class="language-csharp">public class CustomEntryRenderer : ViewRenderer&lt;Entry, EditText&gt;</code></pre>

In the Custom Renderer class override the `OnElementChanged` method that renders the native control and write logic to customize the control:

<pre><code class="language-cs">protected override void OnElementChanged(ElementChangedEventArgs&lt;CustomEntry&gt; e)
{
    base.OnElementChanged(e);

    if (e.OldElement == null) 
    { 
        EditText editText = new EditText(Context);

        _defaultTextColors = editText.TextColors;
        _defaultPlaceholderColors = editText.HintTextColors;

        SetNativeControl(editText);
    }

    UpdateText(); 
    UpdateTextColor();
    //... 
}</code></pre>

This method is called when the corresponding Xamarin.Forms control is created.

Override the `OnElementPropertyChanged` method that responds to any `BindableProperty` change:

<pre><code class="language-csharp">protected override void OnElementPropertyChanged(object sender, PropertyChangedEventArgs e)
{
    if (e.PropertyName == CustomEntry.TextProperty.PropertyName)
        UpdateText();
    else if (e.PropertyName == CustomEntry.TextColorProperty.PropertyName)
        UpdateTextColor();
    // ...

    base.OnElementPropertyChanged(sender, e); 
}</code></pre>

This method is called each time an element's property has changed.

Add the `ExportRenderer` attribute to the custom renderer class to specify that it will be used to render the Xamarin.Forms control:

<pre><code class="language-csharp">
[assembly: ExportRenderer(typeof(CustomEntry), typeof(CustomEntryRenderer))]
namespace MyApp.Droid
{
    public class CustomEntryRenderer : EntryRenderer
    {
        // ...
    }
}</code></pre>

This attribute is used to register the custom renderer with Xamarin.Forms.

The `EntryRenderer` class exposes the `OnElementChanged` method, which is called when the Xamarin.Forms control is created to render the corresponding native control. This method takes an `ElementChangedEventArgs` parameter that contains two properties, `OldElement` and `NewElement`. These properties represent the Xamarin.Forms Element to which the renderer was attached, and the Xamarin.Forms Element to which the renderer is now attached, respectively. The first time a View is rendered, the `OldElement` property is `null` and the `NewElement` property contains a reference to the newly initialized control.

An overridden version of `OnElementChanged` in `CustomEntryRenderer` is the place to perform the native control customization. A typed reference to the native control being used on the platform can be accessed through the `Control` property. In addition, a reference to the Xamarin.Forms control that's being rendered can be obtained through the `Element` property.

Overriding the `OnElementPropertyChanged` method, allows us to respond to `BindableProperty` changes on the Xamarin.Forms control.

Nothing is really new in this example so far. It's just a small review on how to work with Custom Renderers in Xamarin.Forms. Now let's go to .NET MAUI!

### Why switch from Renderers to .NET MAUI architecture?

To understand the motivations that drive the change from renderers to handlers, we need to know what's wrong or improvable with renderers.

#### 1\. No `ExportRenderer` attribute

The `ExportRenderer` attribute uses assembly scanning when the app starts running, telling Xamarin.Forms to search all the libraries referenced. If this attribute is found, the renderer is registered. It's easy to use, but **ASSEMBLY SCANNING SLOWS DOWN STATUP TIME**.

To avoid this performance hit at startup time, .NET MAUI does not use `ExportRenderer`.

#### 2\. No Overriding `OnElementChanged`

The `OnElementChanged` method leads to much confusion:

*   When should you use `OldElement`? 
*   When should you use `NewElement`? 
*   When do you create default values vs subscribing to events?

There's also a bigger problem, in that there's no easy way to subscribe to and unsubscribe from events, which can lead to memory leaks and additional poor performance.

Xamarin.Forms also uses many **private methods** to update properties of the native control. You may need to make a small change, but due to lack of access you end up creating a Custom Renderer larger than necessary.

Solving these problems, and other minor ones is the fundamental objective of handlers.

### .NET MAUI Handlers

.NET MAUI handlers map cross-platform controls to native controls on each platform:

![Custom Handler][4]

For example, on iOS a .NET MAUI handler will map a .NET MAUI `Button` to an iOS `UIButton`. On Android, the `Button` will be mapped to an `AppCompatButton`:

The process for migrating to a custom handler class is as follows:

1.  Create an interface, implementing `IView`.
2.  Create a subclass of the `ViewHandler` class that renders the native control.
3.  In the `ViewHandler` subclass, override the `CreateNativeView` method that renders the native control.
4.  Create the `PropertyMapper` dictionary, which handles what actions to take when property changes occur.
5.  Create a custom control by subclassing the `View` class and implementing the control interface.
6.  Register the handler using the `AddHandler` method in the `MauiProgram` class.

### Example

Create an interface, implementing `IView`:

<pre><code class="language-csharp">public interface ICustomEntry : IView
{
    public string Text { get; }
    public Color TextColor { get; }
}</code></pre>

Create a subclass of the `ViewHandler` class that renders the native control:

<pre><code class="language-csharp">
public partial class CustomEntryHandler : ViewHandler&lt;ICustomEntry, EditText&gt;
{
    
}</code></pre>

**Note:** This is an example for an Android `EditText`.

In the `CustomEntryHandler` class, override the `CreateNativeView` method that renders the native control:

<pre><code class="language-csharp">public partial class CustomEntryHandler : ViewHandler&lt;ICustomEntry, EditText&gt;
{
    protected override EditText CreateNativeView()
    {
        return new EditText(Context);
    }
}</code></pre>

**Note:** This is an example for an Android `EditText`.

Create the `PropertyMapper` dictionary, which handles what actions to take when property changes occur:

<pre><code class="language-csharp">public partial class CustomEntryHandler : ViewHandler&lt;ICustomEntry, EditText>
{
    public static PropertyMapper&lt;ICustomEntry, CustomEntryHandler> CustomEntryMapper = new PropertyMapper&lt;ICustomEntry, CustomEntryHandler>(ViewHandler.ViewMapper)
    {
        [nameof(ICustomEntry.Text)] = MapText,
        [nameof(ICustomEntry.TextColor)] = MapTextColor,
    };
    
    protected override EditText CreateNativeView()
    {
        return new EditText(Context);
    }
    
    static void MapText(EntryHandler handler, ICustomEntry entry)
    {
        handler.NativeView?.Text = entry.Text;
    }
  
    static void MapTextColor(EntryHandler handler, ICustomEntry entry)
    {
        handler.NativeView?.TextColor = entry.TextColor;
    }
}</code></pre>

Create a custom control by subclassing the `View` class and implementing the control interface:

<pre><code class="language-csharp">public class CustomEntry : View, ICustomEntry
{
    public string Text { get; set; }
    public Color TextColor { get; set; }
}</code></pre>

Register the handler using the `AddHandler` method in the `MauiProgram` class:

<pre><code class="language-csharp">public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder.UseMauiApp&lt;App&gt;();

        builder.ConfigureMauiHandlers(collection =&#62;
        {
//#if __ANDROID__
            handlers.AddHandler(typeof(CustomEntry), typeof(CustomEntryHandler));
//#endif
        });

        return builder.Build();
    }
}</code></pre>

### Handlers' Performance Improvements over Custom Renderers

Handlers are accessed through a control-specific interface provided derived from `IView`. This avoids the cross-platform control needing to reference its handler, and the handler needing to reference the cross-platform control. The mapping of the cross-platform control API to the platform API is provided by a Mapper.

It seems like a trivial change, moving from `ViewRenderer` to `ViewHandler`, but it's much more!

In Xamarin.Forms, `ViewRenderer` creates a parent Element. On Android, for example, a `ViewGroup` is created which was used for auxiliary positioning tasks. In .NET MAUI, `ViewHandler` does *not* create any parent Element, helping to reduce the visual hierarchy and improve your app's performance.

Remember how many tasks `OnElementChanged` handled in Xamarin.Forms? This method:

*   Created the native control
*   Initialized default values
*   Subscribed to events
*   Handled `OldElement` and `NewElement`

.NET MAUI simplifies and distributes everything that we did previously in the `OnElementChanged` method in different methods in a simpler way.

### Subscribe to events

The `ViewHandler` class also has methods like `ConnectHandler` and `DisconnectHandler`. `ConnectHandler` is the ideal place to initialize and subscribe to events. `DisconnectHandler` is great for disposing objects and unsubscribing from events:

<pre><code class="language-csharp">public partial class CustomEntryHandler : ViewHandler&lt;ICustomEntry, EditText&gt;
{
    // ...

    protected override void ConnectHandler(EditText nativeView)
    {
        _defaultTextColors = nativeView.TextColors;
        _defaultPlaceholderColors = nativeView.HintTextColors;

        _watcher.Handler = this;
        nativeView.AddTextChangedListener(_watcher);

        base.ConnectHandler(nativeView);
    }

    protected override void DisconnectHandler(EditText nativeView)
    {
        nativeView.RemoveTextChangedListener(_watcher);
        _watcher.Handler = null;

        base.DisconnectHandler(nativeView);
    }
}</code></pre>

### Property Mappers

The `PropertyMapper` is a new concept introduced by Handlers. It is a `Dictionary` that maps the interface's Properties to their associated Actions. It is defined in the interface of our control and it replaces everything that was done in `OnElementPropertyChanged` in Xamarin.Forms:

<pre><code class="language-csharp">public static PropertyMapper&lt;ICustomEntry, CustomEntryHandler&gt; CustomEntryMapper = new PropertyMapper&lt;ICustomEntry, CustomEntryHandler&gt;(ViewHandler.ViewMapper)
{
    [nameof(ICustomEntry.Text)] = MapText,
    [nameof(ICustomEntry.TextColor)] = MapTextColor
};

static void MapText(EntryHandler handler, ICustomEntry entry)
{
    handler.NativeView?.Text = entry.Text;
}

static void MapTextColor(EntryHandler handler, ICustomEntry entry)
{
    handler.NativeView?.TextColor = entry.TextColor;
}</code></pre>

The Mapper, in addition to simplifying how .NET MAUI handles `PropertyChanged` events, also provides more extensibility options. For example, we can choose to modify the Mapper anywhere in our code:

<pre><code class="language-csharp">using Microsoft.Maui;
using Microsoft.Maui.Controls;

public partial class App : Application
{
    public App()
    {
        InitializeComponent();

#if __ANDROID__
        CustomEntryMapper.AppendToMapping(nameof(ICustomEntry.Text), (handler, view) =&gt;
        {
            (handler.NativeView as Android.Widget.EditText)?.Text = view.text + "custom";
        });
#endif
    }
}</code></pre>

### Register the Handler

The `MauiProgram` class contains a `CreateMauiApp` method in which the custom handler must be registered:

<pre><code class="language-cs">public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder.UseMauiApp&lt;App&gt;();

        builder.ConfigureMauiHandlers(collection =&gt;
        {
#if __ANDROID__
            handlers.AddHandler(typeof(CustomEntry), typeof(CustomEntryHandler));
#endif
        });

        return builder.Build();
    }
}</code></pre>

The handler is registered with the `AddHandler` method. This allows us to avoid Xamarin.Forms' Assembly Scanning technique, which was slow and expensive.

## Reusing Effects

Effects allow the native controls on each platform to be customized without having to resort to a custom renderer implementation.

With the new extensibility possibilities of .NET MAUI Handlers, the use of Effects will probably decrease. For example, we can customize the Entry control by eliminating the underline with just a few lines:

<pre><code class="language-csharp">#if __ANDROID__
        Microsoft.Maui.Handlers.EntryHandler.EntryMapper.AppendToMapping("NoUnderline", (h, v) =>
        {
            h.NativeView.BackgroundTintList = ColorStateList.ValueOf(Colors.Transparent.ToAndroid());
        });
#endif</code></pre>

However, effects still exist in .NET MAUI and porting effects from a Xamarin.Forms app is straightforward.

### Effects in Xamarin.Forms

The process for creating an effect in Xamarin.Forms in each platform-specific project is as follows:

1.  Create a subclass of the `PlatformEffect` class.
2.  Override the `OnAttached` method, and write logic to customize the control.
3.  Override the `OnDetached` method, and write logic to clean up the control customization, if required.
4.  Add a `ResolutionGroupName` attribute to the effect class. 
    *   This attribute sets a company-wide namespace for Effects, preventing collisions with other effects with the same name
    *   **Note:** this attribute can only be applied once per project.
5.  Add an `ExportEffect` attribute to the effect class. 
    *   This attribute registers the effect with a unique ID that's used by Xamarin.Forms, along with the group name, to locate the effect prior to applying it to a control
    *   The attribute takes two parameters – the type name of the effect, and a unique string that will be used to locate the effect prior to applying it to a control.

The following example shows an Android effect named `FocusEffect` that changes the background color of control, based on whether it has focus:

<pre><code class="language-csharp">using System;
using Xamarin.Forms;
using Xamarin.Forms.Platform.Android;

[assembly: ResolutionGroupName("MyCompany")]
[assembly: ExportEffect(typeof(EffectsDemo.Droid.FocusEffect), nameof(EffectsDemo.Droid.FocusEffect))]
namespace EffectsDemo.Droid
{
    public class FocusEffect : PlatformEffect
    {
        Android.Graphics.Color originalBackgroundColor = new Android.Graphics.Color(0, 0, 0, 0);
        Android.Graphics.Color backgroundColor;

        protected override void OnAttached()
        {
            try
            {
                backgroundColor = Android.Graphics.Color.LightGreen;
                Control.SetBackgroundColor(backgroundColor);
            }
            catch (Exception ex)
            {
                Console.WriteLine("Cannot set property on attached control. Error: ", ex.Message);
            }
        }

        protected override void OnDetached()
        {

        }

        protected override void OnElementPropertyChanged(PropertyChangedEventArgs args)
        {
            base.OnElementPropertyChanged(args);

            if (View == null)
                return;

            if(args.PropertyName == View.IsFocusedProperty.PropertyName)
            {
                try
                {
                    if(View.IsFocused)
                        Control.SetBackgroundColor(originalBackgroundColor);
                    else
                        Control.SetBackgroundColor(backgroundColor);
                }
                catch (Exception ex)
                {
                    Console.WriteLine("Cannot set property on attached control. Error: ", ex.Message);
                }
            }
        }

        // ...
    }
}</code></pre>

In this example, the `OnAttached` method calls the `SetBackgroundColor` method to set the background color of the control to `LightGreen`, and also stores this color in a field. This functionality is wrapped in a try/catch block in case the control the effect is attached to does not have a `SetBackgroundColor` property. No implementation is provided by the `OnDetached` method because no cleanup is necessary.

The `OnElementPropertyChanged` override responds to `BindableProperty` changes on the Xamarin.Forms control. When the `IsFocused` property changes, the background color of the control is changed to white if the control has focus, otherwise it's changed to light green. This functionality is wrapped in a try/catch block in case the control the effect is attached to does not have a `BackgroundColor` property.

The following XAML code example shows an `Entry` control to which the `FocusEffect` is attached:

<pre><code class="language-csharp">&lt;Entry Text="Effect attached to an Entry" ...&gt;
    &lt;Entry.Effects&gt;
        &lt;local:FocusEffect /&gt;
    &lt;/Entry.Effects&gt;
    ...
&lt;/Entry&gt;</code></pre>

The `FocusEffect` class subclasses the `RoutingEffect` class, which represents a platform-independent effect that wraps an inner effect that is usually platform-specific. The `FocusEffect` class calls the base class constructor, passing in a parameter consisting of a concatenation of the resolution group name (specified using the `ResolutionGroupName` attribute on the effect class), and the unique ID that was specified using the `ExportEffect` attribute on the effect class. Therefore, when the `Entry` is initialized at runtime, a new instance of the `Effects.FocusEffect` is added to the control's `Effects` collection.

<pre><code class="language-csharp">public class FocusEffect : RoutingEffect
{
    public FocusEffect () : base ($"Effects.{nameof(FocusEffect)}")
    {
    }
}</code></pre>

### Effects in .NET MAUI

A Xamarin.Forms effect can be migrated to .NET MAUI by simply changing the namespace from `Xamarin.Forms` to `Microsoft.Maui.Controls`:

<pre><code class="language-csharp">using System;
using System.ComponentModel;
using Microsoft.Maui.Controls;

namespace Effects.Effects
{
    public class FocusRoutingEffect : RoutingEffect
    {

    }

#if WINDOWS
    public class FocusPlatformEffect : Microsoft.Maui.Controls.Compatibility.Platform.UWP.PlatformEffect
    {
        public FocusPlatformEffect() : base()
        {
        }

        protected override void OnAttached()
        {
            ...
        }

        protected override void OnDetached()
        {
        }
    }
#elif __ANDROID__
    public class FocusPlatformEffect : Microsoft.Maui.Controls.Compatibility.Platform.Android.PlatformEffect
    {
        Android.Graphics.Color originalBackgroundColor = new Android.Graphics.Color(0, 0, 0, 0);
        Android.Graphics.Color backgroundColor;

        protected override void OnAttached()
        {
            try
            {
                backgroundColor = Android.Graphics.Color.LightGreen;
                Control.SetBackgroundColor(backgroundColor);
            }
            catch (Exception ex)
            {
                Console.WriteLine("Cannot set property on attached control. Error: ", ex.Message);
            }
        }

        protected override void OnDetached()
        {
        }

        // ...
    }
#elif __IOS__
    public class FocusPlatformEffect : Microsoft.Maui.Controls.Compatibility.Platform.iOS.PlatformEffect
    {
        // ...
    }
#endif
}</code></pre>

#### Register the Effect

The `MauiProgram` class contains a `CreateMauiApp` method in which the effect must be registered:

<pre><code class="language-cs">public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder.UseMauiApp&lt;App&gt;();

        builder.ConfigureEffects(effects =&gt;
        {
            effects.Add&lt;FocusRoutingEffect, FocusPlatformEffect&gt;();
        });
        return builder.Build();
    }
}</code></pre>

The effect is registered with the `ConfigureEffects` method.

## Other changes

As a general rule, all XAML-related concepts in Xamarin.Forms will work without requiring changes in .NET MAUI, except changes in namespaces. In this way, concepts such as Behaviors, Converters, and Triggers have exactly the same API.

### Converters

Let's see an example using a Converter.

#### IValueConverter in Xamarin.Forms

<pre><code class="language-csharp">using System;
using System.Globalization;
using Xamarin.Forms;

namespace Converters
{
    public class IntToBoolConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return (int)value != 0;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return (bool)value ? 1 : 0;
        }
    }
}</code></pre>

#### IValueConverter in .NET MAUI

<pre><code class="language-csharp">using System;
using System.Globalization;
using Microsoft.Maui.Controls;

namespace Converters
{
    public class IntToBoolConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return (int)value != 0;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return (bool)value ? 1 : 0;
        }
    }
}</code></pre>

*What is the difference?*. The code is exactly the same except for one detail, namespaces. Xamarin.Forms namespace changes to **Microsoft.Maui.Controls** namespace.



 [1]: https://github.com/dotnet/maui/wiki/Migrating-from-Xamarin.Forms-(Preview)
 [2]: https://devblogs.microsoft.com/xamarin/wp-content/uploads/sites/44/2021/11/evolve-architecture.png
 [3]: https://devblogs.microsoft.com/xamarin/wp-content/uploads/sites/44/2021/11/custom-renderer.png
 [4]: https://devblogs.microsoft.com/xamarin/wp-content/uploads/sites/44/2021/11/custom-handler.png