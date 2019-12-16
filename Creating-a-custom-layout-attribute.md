# Remarks
Attributes with the defined `IGUILayoutOption` interface can be applied to members declared into classes derived from `UIDescriptor` to configure their layout properties.

You could need your own layout option attributes to manage the properties of custom GUI fields, or for define the complex behavior for existing ones.

* In case if a element is not suitable for your option then just end a handling. You mustn't throw `System.InvalidCastException`. Your attributes can be applied to the class derived from the `UIDescriptor`, in that case they will be called for every instantiated field not only for a certain one.
* Try to make attributes stable and prevent any reasons to cause throw. Inform the user about errors through the `MessageBox` or logs. Unstable UI can lead to losing user information or make an app impossible for use. A dropped layout option is a better solution than a crashed application.

# Example
In the following example the Background property for the `FontSize` instance will be overridden by the defined one.
The example is a modified built-in `FontSizeAttribute` source.

#### C#
```
// Placing attribute the options namespace.
namespace WpfHandler.UI.AutoLayout.Options
{
    /// <summary>
    /// Defines a text font size for the control.
    /// </summary>
    [AttributeUsage(AttributeTargets.Field | AttributeTargets.Property |
                    AttributeTargets.Class | AttributeTargets.Struct,
                    AllowMultiple = false, Inherited = true)]
    public class FontSizeAttribute : 
        Attribute, 
        IGUILayoutOption, 
        ILayoutSize 
    {
        /// Size of the font in points.
        public double Size { get; set; } = 14;

        // The handler that will be called by the autolayout
        // handler during processing the element.
        public void ApplyLayoutOption(FrameworkElement element)
        {
            // Try to cast into control to get access to the property.
            if(element is System.Windows.Controls.Control control)
            {
                // Apply size if casted.
                control.FontSize = Size;
            }
        }
    }
}
```

Note that the `FontSizeAttribute` implements the `ILayoutSize` interface. That interface is recomended to use for an every layour option attribute whitch operate any size-like parameters.

# Links
#### Relative pages
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)
* [IGUIField](https://github.com/ElbyFross/wpf-handler/wiki/IGUIField)
* [Layout attribus overiview](https://github.com/ElbyFross/wpf-handler/wiki/Layout-attributes-overivew)