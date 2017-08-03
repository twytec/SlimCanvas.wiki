### Android

Create new project in Visual Studio with Android Blank App template. Install [SlimCanvas](https://www.nuget.org/packages/TWyTec.SlimCanvas/) with Nuget Package Manager (TWyTec.SlimCanvas).

Open Main.axml file in Resources > layout and go to Source tab.

Edit LinearLayout to

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:id="@+id/root" />
```

Open MainActivity.cs file and edit OnCreate methode to

```C#
protected override void OnCreate(Bundle bundle)
{
    base.OnCreate(bundle);

    // Set our view from the "main" layout resource
    SetContentView(Resource.Layout.Main);

    var root = FindViewById<LinearLayout>(Resource.Id.root);

    //Create new Canvas
    SlimCanvas.Droid.SlimCanvasDroid slim = new SlimCanvas.Droid.SlimCanvasDroid(this);
    root.AddView(slim);

    //Get portable Canvas
    var canvas = slim.SlimCanvasPCL;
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

### iOS

Create new project in Visual Studio with iOS Universal Single View App template. Install [SlimCanvas](https://www.nuget.org/packages/TWyTec.SlimCanvas/) with Nuget Package Manager (TWyTec.SlimCanvas).

Open Main.storyboard and add give the view a name (mainRoot). Open ViewController and edit ViewDidLoad method

```C#
public override void ViewDidLoad()
{
    base.ViewDidLoad();
    // Perform any additional setup after loading the view, typically from a nib.

    var stack = new UIStackView(mainRoot.Frame)
    {
        Axis = UILayoutConstraintAxis.Vertical
    };
    mainRoot.AddSubview(stack);

    //Create new Canvas
    SlimCanvas.iOS.SlimCanvasIOS slim = new SlimCanvas.iOS.SlimCanvasIOS();
    stack.AddArrangedSubview(slim);

    //Get portable Canvas
    var canvas = slim.SlimCanvasPCL;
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

### Windows UWP

Create new project in Visual Studio with Windows Universal Blank App template. Install [SlimCanvas](https://www.nuget.org/packages/TWyTec.SlimCanvas/) with Nuget Package Manager (TWyTec.SlimCanvas).

Open MainPage.xaml file and give the Grid a name 

```XML
<Grid x:Name="rootGrid" Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

</Grid>
```

Open MainPage.xaml.cs file and edit MainPage methode

```C#
public MainPage()
{
    this.InitializeComponent();

    //Create new Canvas
    SlimCanvas.UWP.SlimCanvasUWP slim = new SlimCanvas.UWP.SlimCanvasUWP();
    rootGrid.Children.Add(slim);

    //Get portable Canvas
    var canvas = slim.SlimCanvasPCL;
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