# Remarks
* The text control that follow the common style of framework's controls.
* Compatible with the autolayout conception via the [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor).
* Implements the `ILable` interface that allow to be dinamycly localyzed by binding to the `GUIContent`.
* Implements the `ILayoutOrientation` interface that allow to change the layout direction of the options' elements.
* Implements the [IGUIField](https://github.com/ElbyFross/wpf-handler/wiki/IGUIField) interface.
* Handle the `IGUIField.ValueChanged` event to respond when the user clicks a `IGUIField`.

# Examples
## XAML + Code behind
In that example we will declare the field at the XAML file and the `TextChanged` event handler at the code behind.
#### XAML
Defining the static Array resource. It will be used as a source of the toggles groups element.
```
<Window.Resources>
   <!--The static collection that will be used as 
    the source from the XAML defined FlatTogglesGroup-->
    <x:Array Type="{x:Type ui:GUIContent}" x:Key="xamlStaticSource">
        <!--Decalring the content that could be localised 
        by decalring `TitleLocalizationResourseKey` in localization dictionaries-->
        <ui:GUIContent DefaultTitle="Static option 1" TitleLocalizationResourseKey="stOpt1"/>
        <ui:GUIContent DefaultTitle="Static option 2" TitleLocalizationResourseKey="stOpt2"/>
        <ui:GUIContent DefaultTitle="Static option 3" TitleLocalizationResourseKey="stOpt3"/>
    </x:Array>        
</Window.Resources>
```
Adding the `FlatTogglesGroup` to the layout. Applying the `xamlStaticSource` defined at the previous code block like a `FieldsContent`.

Adding the `FlatTogglesGroup_ValueChanged` as a hadler for the `ValueChanged` event.
```
<wpfh:FlatTogglesGroup FieldsContent="{StaticResource xamlStaticSource}" 
                       Foreground="White"
                       ValueChanged="FlatTogglesGroup_ValueChanged"/>
```

In the code bihind declaring the handler.
#### C#
```
private void FlatTogglesGroup_ValueChanged(IGUIField obj)
{
    // Receiving the FlatTogglesGroup element.
    var group = obj as FlatTogglesGroup;

    // Show the message box with the current selected option.
    MessageBox.Show("\"" + group.Value + "\" is selected.");
}
```

## UIDescriptor
That example shows the way to create an `FlatTogglesGroup` field into the UI built by auto layout handler.

```
Declaring the enum that will be used like a source.

public enum StateEnum
{
   Off, On
}
```
Declaring the field of with enum type. Setting the default value.

Apply the horizontal orientation for that case. 
> The default orientation is `Vertical`.
```
/// The toggle group with a horizontal layout of the options.
[Orientation(Orientation.Horizontal)]
public StateEnum highlightState = StateEnum.Off;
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