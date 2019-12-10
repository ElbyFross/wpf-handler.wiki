# Description
The animated button with the transparent background.
Implements the `ILable` interface that allow to by dinamycly localyzed by binding to the `GUIContent`.

## Events
Handle the ButtonBase.Click event to respond when the user clicks a Button.

### Example: XAML + Code behind
In that example we will declare the button at the XAML file and declare the ClickCallback event handler
#### XAML
```
```
#### Code bihind
```
```

### Example: (Code behind only)
```
```

## Custom themes
Button control will try to load `"FlatButton"` resource via `Application.Current.FindResource()`. Using that encounter you can override an applied style.

### Theme XAML dictionary example
Overriding dependency properties for FlatButton controls.
Applying as dynamic resources to have opportunity change them at runtime without reloading styles.
```
<Style x:Key="FlatButton" TargetType="controls:FlatButton">
    <Setter Property="Background" Value="{DynamicResource textButtonBackground}" />
    <Setter Property="Foreground" Value="{DynamicResource textButtonForground}" />
</Style>
```
Declaring the brushes relative to the properties.
```
<SolidColorBrush x:Key="textButtonBackground" Color="Transparent"/>
<SolidColorBrush x:Key="textButtonForground" Color="#003459"/>
```
### More
You can find more information at pages:
* [Palette management](https://github.com/ElbyFross/wpf-handler/wiki/palettemanagement)
* [Dictionaries](https://github.com/ElbyFross/wpf-handler/wiki/dictionaries)

# Example
## XAML + Code behind
### XAML 
```
```

### Code behind
```
```

## XAML only
```

```

## Code behind only
```

```

# Links
### Projects

### Relative pages
[How to add localization](https://github.com/ElbyFross/wpf-handler/wiki/Localization)