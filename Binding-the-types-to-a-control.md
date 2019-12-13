# How it work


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

# Links
### Projects

### Relative pages