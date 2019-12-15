# Remarks
* The text control that follow the common style of framework's controls.
* Compatible with the autolayout conception via the [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor).
* Implements the `ILable` interface that allow to be dinamycly localyzed by binding to the `GUIContent`.
* Implements the [IGUIField](https://github.com/ElbyFross/wpf-handler/wiki/IGUIField) interface.
* Handle the `IGUIField.ValueChanged` event to respond when the user clicks a `IGUIField`.

# Examples
## XAML + Code behind
In that example we will declare the field at the XAML file and the `TextChanged` event handler at the code behind.
#### XAML
```
```
#### C#
```
```

## Code behind only
In that example we will declare the field and it's handler via the code behind.
#### C#
``` 
```

## UIDescriptor
That example shows the way to create an `FlatTogglesGroup` field into the UI built by auto layout handler.

```
// The enum member

// The string array source
```

# Custom themes
Button control will try to load `"FlatTextBox"` resource via `Application.Current.FindResource()`. Using that encounter you can override an applied style.

## Theme XAML dictionary example
Overriding dependency properties for `FlatTextBox` controls.
Applying as dynamic resources to have opportunity change them at runtime without reloading styles.

#### XAML
```
```
Declaring the brushes relative to the properties.

#### XAML
```
```

# Links
### Projects
* [TogglesGroupExample](https://github.com/ElbyFross/wpf-handler/tree/Examples/Examples/Controls%20using/TogglesGroupExample)
### Relative pages
* [How to add localization](https://github.com/ElbyFross/wpf-handler/wiki/Localization)
* [Palette management](https://github.com/ElbyFross/wpf-handler/wiki/palettemanagement)
* [Dictionaries](https://github.com/ElbyFross/wpf-handler/wiki/dictionaries)