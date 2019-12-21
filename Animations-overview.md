# Remarks
The **WPFH** contains a bunch of animation handlers that allow you to simplify animation process for your UI controls.

* All animation handlers stored into the `WpfHandler.UI.Animations` namespace.
* For starting animation you should call a static `StartStoryboard` method located into the animation class. Example `FloatAnimation.StartStoryboard(...);`

# Overview
* **FloatAnimation** - allows to animate `float` properties. **Example:** `Opacity`
* **GridLengthAnimation** - allows to animate `GridLength` properties. **Example:** `Width`, `Height`, etc.
* **ThinknessAnimation** - allows to animate `Tinkness` properties. **Example:** `Margin`
* **ObjectAnimation** - allows to animate `object` properties.

# Examples
A following example will manage an `Opacity` property of the element defined via a XAML.

Defining an element.
#### XAML
```
<Label x:Name="element" Content="Example"/>
```

Starting an animation for the instiniated element. 
#### C#
```
Animations.FloatAnimation.StartStoryboard(
    element, // Set a target element.
    element.Name, // Set the element' name.
    new PropertyPath(Control.OpacityProperty), // Set a property path.
    new TimeSpan(0,0,0,0,300), // Set 300ms as duration.
    FillBehavior.Stop, // Defining a behavior after finish.
    1,  // Set the start Opacity value.
    0); // Set the target opacity value.
```