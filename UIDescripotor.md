# Description
A class derived from the **UIDescriptor** becomes compatible with a Autolayout handlers of the **WPFH**.
In such class you can define your 

# Remarks
* Some **ILayoutOption** attributes can be applied to the derived class. In that case they will applied to the every declared member (if the member is compatible).
* A class derived from the **UIDescriptor** can containes **nested UIDescriptor members**. Such members will be shifted by horizontal and applied as the sub layouts **in case if their types haven't binded controls**.

# Examples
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