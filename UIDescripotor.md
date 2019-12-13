# Description
A class derived from the **UIDescriptor** becomes compatible with a Autolayout handlers of the **WPFH**.
In such class you can define your 

# Remarks
* Some **ILayoutOption** attributes can be applied to the derived class. In that case they will applied to the every declared member (if the member is compatible).
* A class derived from the **UIDescriptor** can containes **nested UIDescriptor members**. Such members will be shifted by horizontal and applied as the sub layouts **in case if their types haven't binded controls**.
* Members of the descriptor have unstable order in case if you use not only fields/proprties members but the both at the same time. In that case you should define the order of every member by the [Order attribute](https://github.com/ElbyFross/wpf-handler/wiki/Order-Attribute).
* For be the part of autolayout a **IGUIField** element must be defined into the handler like a binded to the some types.
The default Type to IGUIField bindings you can find [here](https://github.com/ElbyFross/wpf-handler/wiki/Types-binded-to-control).   

# How to use
## Capter 1 : A simple descriptor
In that example we will consider a simple UI panel descriptor.

Let's declare used namespaces.
Here provided the recommended using heder for the every class derived from the **UIDescripotor**
```
using System.Collections.Generic;
using System.Windows.Controls;
using WpfHandler.UI.AutoLayout.Configuration;
using WpfHandler.UI.AutoLayout.Controls;
using WpfHandler.UI.AutoLayout.Options;
using WpfHandler.UI.AutoLayout;
```

Now declare the class, that will inherit the **Descriptor**.
```
public class ExamplePanelDescriptor : UIDescriptor
{
   // Here will be declared members.
}
```

Let's add the common collor for foreground property of the elements.
The [IGUILayoutOption](https://github.com/ElbyFross/wpf-handler/wiki/IGUILayoutOption) arguments applied to the class will affect all the elements.
```
[Foreground("WhiteSmoke")]
public class ExamplePanelDescriptor : UIDescriptor
...
```

Declare the few simple elements into the class bounds.
```
// Prperty that will attached to the UI like the string field.
[Order(100)]
public string stringField = "sample text";

// Prperty that will attached to the UI like the int field.
[Order(200)]
public int IntProperty { get; set; } = 0;
```
The order attribute defines the position of the element into the UI elements colleciton.
> In case if all the members of the descriptor is fields only (or properties only) the Order attribute is unnecessary, because elements can be sorted by declaring order. In other case order will be unstable and should be redefined.

> The good practice in defining of the orders is use the numbers multiplied to 100 or 1000. That allow you to insert other members in future without affecting old ones.

## Chapter 2 : A complex descriptor
In that example we will modify previous one and add a new markups and elements.

List start form adding the switcher that will do something.
```
// The enum that will be used as the source for the toggle element.
enum SwitcherState
{
    On,
    Off
}

// The member that will attached to the GUI.
public SwitcherState state == SwitcherState.Off;
```

Now we'll add the handler that will react on the state changes.
For that in the construtor we shold subscribe on the `Loaded` event, that will occurs when UI based on that descriptor will be ready to use.

In the loaded callback we looking for the UI element binded to the `state` member. After receiving the instance we can subscribe on the `IGUIField.ValueChanged` event to handle UI update.
```
// Descripotr costructor.
public ExamplePanelDescriptor()
{
    // Subscribing on the event that occurs when UI based on that descriptor will be loaded.
    Loaded += ExamplePanelDescriptor;
}

// Callback that occurs whe UI is ready.
private void ExamplePanelDescriptor_Loaded(UIDescriptor obj)
{
    // Receiving the IGUIField generated from the state member.
    var stateField = GetFieldByMember("state");

    // Subscribing on the state value changes.
    stateField.ValueChanged += delegate (IGUIField objw)
    {
        // Do someting.
    }
}
```
Now you know how to make your UI more interactive and how to get the generated GUI elements from the code behind.


## Capterr 3: Headers
It's time to make you more structured and ergonomic. For that we will add the `Header` attributes to the members.
```
[Header(Default Personal info", "pi_localization")]
public string firstName = "";
public string lastName = "";
```
```
using System.Collections.Generic;
using System.Windows.Controls;
using WpfHandler.UI.AutoLayout.Configuration;
using WpfHandler.UI.AutoLayout.Controls;
using WpfHandler.UI.AutoLayout.Options;
using WpfHandler.UI.AutoLayout;

namespace Example.UIDescriptors
{
    // Defining the common foreground color for all element of that layout.
    [Foreground("WhiteSmoke")]

    // Defining properties of all autolayout elements in that layout.
    [AutoCollectionProperties(BackplateBackground = "#00A8E8", // Defining the backpate callor.
                              SpliterColor = "#007ea7", // Defining the spliters callor.
                              CornerRadius = 2)] // Changing the default corners radius.
    public class LayoutPropertiesPanel : UIDescriptor
    {
        public enum Modes
        {
            Normal,
            Advanced,
            Pro
        }

        public enum State
        {
            On,
            Off
        }

        public string disorderedField = "s-ad2";

        [Order(0)]
        public string a = "abs";

        [Order(10)]
        [EndGroup]
        [Header("Test header", "testheader")]
        public string testString2 = "field one";

        [Order(20)]
        [Space]
        [Content("TEST CUSTOM")]
        public string TestStringProp { get; set; } = "prop test 2";

        [Order(30)]
        [Height(40)]
        [LabelWidth(50)]
        public float testFloat = 4;


        [Order(110)]
        [EndGroup]
        [Header("TEST HEADER 2", "testheader2", DefaultState = false)]
        public float testFloat223sd = 4;

        [Foreground("Yellow")]
        public Modes enumField = Modes.Advanced;

        [Content]
        [Orientation(Orientation.Horizontal)]
        public Modes enumFieldRaw = Modes.Pro;

        [Orientation(Orientation.Horizontal)]
        [Content("STATE")]
        [Content("Enabled")]
        public State state = State.Off;

        [EndGroup]
        [Header("Collections test", "testheader2")]
        [Order(-3)]
        public List<object> objCollection = new List<object>();

        [Order(-2)]
        [AutoCollectionProperties(RemoveButtonVisibile = false, CornerRadius = 2)]
        public List<int> intCollection = new List<int>();

        [Order(-1)]
        [AutoCollectionProperties(
            BackplateBackground = "WhiteSmoke",
            SpliterColor = "LightGray",
            SplitersDraw = false)]
        public string[] stringArray = new string[] { "1", "2", "3", "4", "5" };

        public List<object> callbackHandling = new List<object>();

        public LayoutPropertiesPanel()
        {
            // Adding the complex collection of the controls to the collectio nview.
            objCollection.Add(Modes.Pro);
            objCollection.Add(43);
            objCollection.Add("String");

            // Subscribing to the loading event.
            Loaded += LayoutPropertiesPanel_Loaded;
        }

        // Occurs when root control is loaded.
        private void LayoutPropertiesPanel_Loaded(UIDescriptor obj)
        {
            // Getting the field binded to the member.
            var field = GetFieldByMember("callbackHandling");

            // Casting the field to the AutoCollection.
            var ac = field as WpfHandler.UI.Controls.AutoCollection;


            // Overriding the default OnAdd callback.
            ac.OnAddClick += delegate (object sender)
            {
                System.Windows.MessageBox.Show("Custom add");
            };

            // Overriding the default OnRemove callback.
            ac.OnRemoveClick += delegate (object sender)
            {
                System.Windows.MessageBox.Show("Custom remove");
            };
        }
    }
}
```

# Links
### Projects

### Relative pages