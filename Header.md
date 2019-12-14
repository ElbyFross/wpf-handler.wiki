# Remarks
The control for structurizing of the UI. 

In case of managing UI via the autolayout handler or manual calls of `OnLayout` handlers allow to auto hide elements attched to the child layout, till the call of `EndGroup` attribute (into UIDescriptor) or `LayoutLayer.GoUpper()` method (in the case of manual  layers managment) for the current layer.

* Implements the `ILable` interface that allow to be dynamically localized by binding to the `GUIContent`.
* `IGUIField.Value` represent the opened\closed state of the header in `bool` format.
* The control's **arrow icon** can be hide by the `ArrowVisible` property.
* Due to the header's label element takes the entire space of the element and there is no reasone to crop it relative to included features the `ILable.LabelWidth` property is not supported and will throw `System.NotSupportedException`.

# Examples
## UIDescriptor
In that example we will add the headers to the small autolayout based GUI.

#### C#
```
// Adding the header with the "Group 1" title.
// That header not bined to the localization syste,.
[Header("Group 1")]
public string field1 = "";
public string field2 = "abs";
```
```
[Header("Subgroup")]

// That header called without closing previous group.
// So it will be affected by the state of the header of the `group 1`.

// That mean that the child fields of that header and itself will be hidden
// in case if "Group 1" will be minimized.

// Child fields for the "Subgroup" layout.
public string filed3 = "";
public string filed4 = "";
```
```
[EndGroup] // Closing the "Subgroup" layout.
[EndGroup] // Closing the "Group" layout.
[Header("Group 2")] // Starting the "Group 2" layout.
public string field5 ="";
```

# Links
### Relative pages
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)
* [Controls overview](https://github.com/ElbyFross/wpf-handler/wiki/New-controls-overview)