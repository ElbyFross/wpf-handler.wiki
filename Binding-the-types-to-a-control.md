# How it work
You can define the bond of any **Type** to a certain [IGUIField](https://github.com/ElbyFross/wpf-handler/wiki/IGUIField) control. 

In case if during layout handler operations the type of a member not has a binding then hendler will check the binding for every `BaseType` of that type.
> Explanation: You have member `A` with a`SomeType` type inherited from a `SomeParentType`. If the `SomeType` hasn't bonded to an any `IGUIField` control that layout handler will take the `SomeParentType` and check that bond for it. If `SomeParentType` also not bonded to the field control than will be checked the next parent till the `BaseType` become null.

# Remarks
* If the **Type** (or one of the **base types** of that type) binding not found among the registered then the member will be **skipped** by autolayout handler without error.
* One **Type** can be binded only to a **one control**. Controls with the same Type binding **will override** each other.  

# Default bindings
* `System.String` to [FlatTextBox](https://github.com/ElbyFross/wpf-handler/wiki/FlatTextBox)
* `System.Int32` to [FlatTextBox](https://github.com/ElbyFross/wpf-handler/wiki/FlatTextBox) with the `ValueMode = Mode.Int`
* `System.Single` to [FlatTextBox](https://github.com/ElbyFross/wpf-handler/wiki/FlatTextBox) with the `ValueMode = Mode.Float` 
* `System.Double` to [FlatTextBox](https://github.com/ElbyFross/wpf-handler/wiki/FlatTextBox) with the `ValueMode = Mode.Double`  
* `Enum` to [FlatTogglesGroup](https://github.com/ElbyFross/wpf-handler/wiki/FlatTogglesGroup)
* `Array` to [AutoCollection](https://github.com/ElbyFross/wpf-handler/wiki/AutoCollection)
* `ICollection` to [AutoCollection](https://github.com/ElbyFross/wpf-handler/wiki/AutoCollection)

# Custom binding
For create the bond between a type and `IGUIField` you should define the `AutoLayout.Configuration.TypesCompatible` attribute to the control class.

Below provided an example of binding the [FlatTextBox](https://github.com/ElbyFross/wpf-handler/wiki/FlatTextBox) control to the `int`, `float`, `double, and `string` types.
#### C#
```
[AutoLayout.Configuration.TypesCompatible(
                          typeof(int), 
                          typeof(float), 
                          typeof(double), 
                          typeof(string))]
public partial class FlatTextBox : TextFieldControl, IGUIField
{
   // Control's code
}
```

Until the bond between the `FlatTextBox` and defined types will be overrided by an other `TypesCompatible` with the same type the all members of that types will be operated via `FlatTextBox` in case of handling by and auto layout.
# Links
### Relative pages
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)
* [IGUIField](https://github.com/ElbyFross/wpf-handler/wiki/IGUIField)