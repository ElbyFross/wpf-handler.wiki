# Remarks
Creating of controls for the **WPFH** not different from the process of the creating of controls for a regular **WPF**. 

Below provided some recommendations and rules that could improve life quality for your and other developers relative to developments focused on (or powered by) the **WPFH**.

## Field controls
If you want to use you control as a GUI field binded to a meber from an UI descriptor, that you must implement the `IGUIField` interface for your control. More about you can read

### See also:
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)
* [Binding the types to a control](https://github.com/ElbyFross/wpf-handler/wiki/Binding-the-types-to-a-control)
* [IGUIField](https://github.com/ElbyFross/wpf-handler/wiki/IGUIField)
* [IGUIElement](https://github.com/ElbyFross/wpf-handler/wiki/IGUIElement)

## Orientation control
If you control has a feature that allow to change internal layout orientation then you should implement the `ILayoutOrientation` interface to follow standardization rules.

## Size control
If one of characteristics of your control can be assumed as a Size property you should implement `ILayoutSize` interface to follow standardization rules.

## Toggle control
If the control has a features of a toggle you should implement `ToggleControl` interface to follow standardization rules.

## Lable control
If the control has a lable you should implement `ILable` interface to follow standardization rules. In case of the label is a main content of your control you could to thrown `System.NotSupportedException` for the `LableWidth` property.