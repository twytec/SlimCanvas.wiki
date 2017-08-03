### Hello World with Xamarin Forms

Create new project in Visual Studio with Cross-Platform App template. Set Blank App, UI Technology Xamarin.Forms ans Code Sharing Strategy Portable Class Library. 

Open Nuget Package Manager and browse TWyTec.SlimCanvas.XF. Install [SlimCanvas](https://www.nuget.org/packages/TWyTec.SlimCanvas.XF/) to each platform

![Nuget SlimCanvas.XF](https://github.com/twytec/SlimCanvas/blob/master/NugetSlimCanvasXF.PNG?raw=true)

**Initialize SlimCanvas in each platform**

On Android:
Open MainActivity and edit OnCreate methode

```C#
protected override void OnCreate(Bundle bundle)
{
    TabLayoutResource = Resource.Layout.Tabbar;
    ToolbarResource = Resource.Layout.Toolbar;

    base.OnCreate(bundle);

    //Initialize befor Forms.Init
    SlimCanvas.XF.Droid.SlimCanvasXFDroid.Initialize();

    global::Xamarin.Forms.Forms.Init(this, bundle);
    LoadApplication(new App());
}
```

On iOS:
Open AppDelegate and edit FinishedLaunching methode

```C#
public override bool FinishedLaunching(UIApplication app, NSDictionary options)
{
    //Initialize befor Forms.Init
    SlimCanvas.XF.iOS.SlimCanvasXFiOS.Initialize();

    global::Xamarin.Forms.Forms.Init();
    LoadApplication(new App());

    return base.FinishedLaunching(app, options);
}
```

On UWP:
Open MainPage.xaml.cs and edit MainPage methode

```C#
public MainPage()
{
    this.InitializeComponent();

    //Initialize befor LoadApplication
    SlimCanvas.XF.UWP.SlimCanvasXFUWP.Initialize();

    LoadApplication(new App22.App());
}
```

**Create Canvas**

Open in your portable project the MainPage.xaml file and add a Grid with name

```XML
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:App22"
             x:Class="App22.MainPage">

    <Grid x:Name="rootGrid" />

</ContentPage>
```
Open MainPage.xaml.cs and edit this file

```C#
public MainPage()
{
    InitializeComponent();

    SlimCanvas.XF.SlimCanvasXF slim = new SlimCanvas.XF.SlimCanvasXF();
    rootGrid.Children.Add(slim);
    slim.CanvasLoaded += Slim_CanvasLoaded;
}

private void Slim_CanvasLoaded(SlimCanvas.Canvas slimCanvasPCL)
{
    //Portable Canvas
    var canvas = slimCanvasPCL;
    canvas.Background = new SlimCanvas.View.SolidColorBrush(SlimCanvas.Color.White);

    //Create new Textblock
    SlimCanvas.View.Controls.TextBlock tb = new SlimCanvas.View.Controls.TextBlock()
    {
        Text = "Hallo World",
        FontSize = 30,
        Color = SlimCanvas.Color.DarkGray,
        HorizontalAlignment = SlimCanvas.View.Controls.EnumTypes.HorizontalAlignment.Center,
        VerticalAlignment = SlimCanvas.View.Controls.EnumTypes.VerticalAlignment.Center
    };

    //Add TextBlock to Canvas
    canvas.Children.Add(tb);
}
```
