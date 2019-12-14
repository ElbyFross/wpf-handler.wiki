# Remarks
* The button contol that provides built-in animations and follow the common style of framework's controls.
* Implements the `ILable` interface that allow to be dynamically localized by binding to the `GUIContent`.
* Handle the `FlatButton.Click` event to respond when the user clicks a `FlatButton`.

# Examples
## XAML + Code behind
In that example we will declare the button at the XAML file and the `Click` event handler at the code behind.
#### XAML
```
```
#### C#
```
```

## Code behind only
In that example we will declare the button and it's handler via the code behind.
#### C#
``` 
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

### Relative pages
* [How to add localization](https://github.com/ElbyFross/wpf-handler/wiki/Localization)
* [Palette management](https://github.com/ElbyFross/wpf-handler/wiki/palettemanagement)
* [Dictionaries](https://github.com/ElbyFross/wpf-handler/wiki/dictionaries)