# Remarks
* The text control that follow the common style of framework's controls. 
* Allows to hide the user's input.
* Compatible with the autolayout conception via the [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor).
* Implements the `ILable` interface that allow to be dynamically localized by binding to the `GUIContent`.
* Handle the `TextFieldControl.TextChanged` event to respond when the user changes a `FlatPasswordBox`.
* Handle the `IGUIField.ValueChanged` event to respond when the user changes a `FlatPasswordBox`.

# Examples
## XAML + Code behind
In that example we will declare the password field at the XAML file and the `TextChanged` event handler at the code behind.
#### XAML
```
<Window x:Class="TextFiledControls.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:wpfh="clr-namespace:WpfHandler.UI.Controls;assembly=WpfHandler"
        mc:Ignorable="d"
        Title="Text fields using" Height="480" Width="330" MinWidth="330" MaxWidth="33">

    <wpfh:FlatPasswordBox Label="Prefix label" 
                          Value="User input"
                          ValueChanged="FlatPasswordBox_ValueChanged"/>
</Window>
```
#### C#
```
/// <summary>
/// Occurs when field's value is changed.
/// </summary>
/// <param name="obj">The reference to the sender field.</param> 
private void FlatPasswordBox_ValueChanged(WpfHandler.UI.AutoLayout.IGUIField obj)
{
    // Add yout code that will react on the value change.
}
```

## Code behind only
In that example we will declare the password field and it's handler via the code behind.
#### C#
``` 
// Creating the field element.
var codeBehidField = new WpfHandler.UI.Controls.FlatPasswordBox()
{
    Label = "Password" // Setting the lable.
};

// Adding to the layout. ContentHolder is any panel (Grid, StackPanel, etc.).
contentHolder.Children.Add(codeBehidField);
```

## UIDescriptor
That example shows the way to create an `FlatPasswordBox` field into the UI built by auto layout handler.

Look also: [Autolayout getting started](https://github.com/ElbyFross/wpf-handler/wiki/Autolayout-:-How-it-work)

```
// Defining the string source member.
// Applying the `FlatPasswordBox` as a custom control.

[CustomControl(typeof(FlatPasswordBox))]
public string PasswordProperty { get; set; } = "pass";
```

# Custom themes
Button control will try to load `"FlatPasswordBox"` resource via `Application.Current.FindResource()`. Using that encounter you can override an applied style.

## Theme XAML dictionary example
Overriding dependency properties for `FlatPasswordBox` controls.
Applying as dynamic resources to have opportunity change them at runtime without reloading styles.

#### XAML
```
<Style x:Key="FlatPasswordBox" TargetType="controls:FlatPasswordBox">
   <Setter Property="Background" Value="{DynamicResource canvasBackground}"/>
   <Setter Property="TextBoxForeground" Value="{DynamicResource textboxForeground}"/>
   <Setter Property="TextBoxBackground" Value="{DynamicResource textboxBackground}"/>
</Style>
```
Declaring the brushes relative to the properties.

#### XAML
```
<SolidColorBrush x:Key="textboxForeground" Color="#FFFFFF"/>
<SolidColorBrush x:Key="textboxBackground" Color="#00a9e9"/>
```

# Links
### Projects
* [Text fields example](https://github.com/ElbyFross/wpf-handler/tree/master/Examples/Controls%20using/TextFiledControls)

### Relative pages
* [How to add localization](https://github.com/ElbyFross/wpf-handler/wiki/Localization)
* [Palette management](https://github.com/ElbyFross/wpf-handler/wiki/palettemanagement)
* [Dictionaries](https://github.com/ElbyFross/wpf-handler/wiki/dictionaries)
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescripotor)