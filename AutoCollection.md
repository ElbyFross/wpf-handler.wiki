# Remarks
* Derived from the `CollectionControl`.
* Compatible with the autolayout conception via the `UIDescriptor`.
* Implements the `System.Collections.IList` interface.
* Implements the ` WpfHandler.UI.AutoLayout.IGUIField` interface.
* Handle the `IGUIField.ValueChanged` event to respond when the user changes a `AutoCollection`.
* In case if the `source` is `IsFixedSize` of `IsReadOnly` then blocks the **add** and **remove** buttons, and disabling **reorder** option. 
* In case if the `source` has generic types, then the first one will be used as the default type for the list items during `OnAdd` callback handling. You can override that handler by subscribing the custom handler on the `AutoCollection.OnAddEvent`.

# Examples
## UIDescriptor
In that example we'll consider the few case of the defining `AutoCollection` from the class derived from `UIDescriptor`.

Look also: [Autolayout getting started](https://github.com/ElbyFross/wpf-handler/wiki/Autolayout-:-How-it-work)

### C#
```
// Declaring the int array member.

// The collection binded to that source will not has control buttons.
// Also you would unable to reorder the elements.
// That's caused by the `IsFixedSize` state of the `Array`.

// By default instiniated elements will be represented 
// by `FlatTextBox` control with the `ValueMode` equal to `Mode.Int`.
public int[] intArray = new int[]{0, 1, 2, 3, 4, 5};

// The `List` member fully compatible with 
// all features of the `AutoCollection` control.

// `Add Event` not overridden so the collection will manage 
// the string type (the first generic type) 
// like the default for all new items added via UI.
public List<string> stringList = new List<string>();

// The empty costructor of the descriptor.
public ACExample()
{
    // Adding elemetns to the string list.
    stringList.Add("string 1");
    stringList.Add("string 2");
    stringList.Add("string 3");
}
```

Now let's add a collection with a flexible elements type.
Also we'll costomise the element properties.

### C#
```
public enum Mode
{
    Option1,
    Option2,
    Option3
}


public List<object> flexibleCollection = new List<object>();

public ACExample()
{
   ...

   // Adding the enum field.
   flexibleCollection.Add(Mode.Option1);

   // Adding the string field.
   flexibleCollection.Add("examle text field");

   // Adding the double field.
   flexibleCollection.Add(2.0d); 
}
```