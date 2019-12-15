# Remarks
* The button contol that provides built-in animations and follow the common style of framework's controls.
* Implements the `ILable` interface that allow to be dynamically localized by binding to the `GUIContent`.
* Handle the `FlatButton.Click` event to respond when the user clicks a `FlatButton`.

# Examples
## XAML + Code behind
In that example we will declare the button at the XAML file and the `Click` event handler at the code behind.
#### XAML
```
<!--Adding that button with 
the binded "FlatButton_CMB_Click" click hanfler-->
<wpfh:FlatButton Label="Call a message box" 
                 Click="FlatButton_CMB_Click" />
```
#### C#
```
// The handler binded to the flat button OnClick event.
private void FlatButton_CMB_Click(object sender, RoutedEventArgs e)
{
    // Do something...
}
```

## Code behind only
In that example we will declare the button and it's handler via the code behind.
#### C#
``` 
// A window's constructor.
public MainWindow()
{
    InitializeComponent();

    // Instiniating the button.
    var button = new WpfHandler.UI.Controls.FlatButton()
    {
        // Set the button's lable.
        Label = "Code behid button"
    };

    // Adding the button to the layout.
    contentHolder.Children.Add(button);

    // Subscribing on the click event to handle the button.
    button.Click += CodeBehindButton_Click;
}

// The handler binded to the button instiniated from the code behind.
private void CodeBehindButton_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("The code behind button pressed.");
}
```

# Custom themes
Button control will try to load `"FlatButton"` resource via `Application.Current.FindResource()`. Using that encounter you can override an applied style.

## Theme XAML dictionary example
Overriding dependency properties for FlatButton controls.
Applying as dynamic resources to have opportunity change them at runtime without reloading styles.

#### XAML
```
<Style x:Key="FlatButton" TargetType="controls:FlatButton">
    <Setter Property="Background" Value="{DynamicResource textButtonBackground}" />
    <Setter Property="Foreground" Value="{DynamicResource textButtonForground}" />
</Style>
```
Declaring the brushes relative to the properties.

#### XAML
```
<SolidColorBrush x:Key="textButtonBackground" Color="Transparent"/>
<SolidColorBrush x:Key="textButtonForground" Color="#003459"/>
```

# Links
### Projects
* [FlatButtonExample](https://github.com/ElbyFross/wpf-handler/tree/Examples/Examples/Controls%20using/FlatButtonExample)

### Relative pages
* [How to add localization](https://github.com/ElbyFross/wpf-handler/wiki/Localization)
* [Palette management](https://github.com/ElbyFross/wpf-handler/wiki/palettemanagement)
* [Dictionaries](https://github.com/ElbyFross/wpf-handler/wiki/dictionaries)