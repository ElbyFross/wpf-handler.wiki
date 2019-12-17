# Remarks
The complex control that provides an API and UI controls for grid management. The data handels by developer.

* Isn't a `IGUIField` and can't be used by a autolayout handler.
* Data filling must be provided through a delegate subscribed on the `OnElementIstiniation`. The SelectableGrid will call subscribers and request an `UIElement` relative to the coords. 

# Examples
The following example considering a some complex control that using `wpfHandler:SelectableGrid` features and use it as a tool.

In the xaml ducument of the control we declaring the `SelectableGrid` control. Add the name for get the lement from a code behind.

There we also define brushes of the element via properties `SelectedBorderBackground` and `SelectedGridBackground`. More about you can read in the full documentations shared with the repository.

Define the `CellSize` and `CellsSpace` for the element bia binding the properties of your control.
#### XAML
```
<wpfHandler:SelectableGrid Name="grid" 
                           SelectedBorderBackground="#DBDBDB"
                           SelectedGridBackground="#DBDBDB"
                           CellSize="{Binding CellSize}"
                           CellsSpace="{Binding CellsSpace}"/>
```

The following code contains an example constructor for the control.

In the constructor we should subscribe on events to fill the grid
and bind the UI with a data handlers.
#### C#
```
// An empty constructor.
public GridUsingControl()
{
    InitializeComponent();

    // Subscribe on data update events.
    grid.OnElementIstiniation += UpdateDataElementHandler;

    // Subscribing on the event when whole the grid will selected
    // by a click to the grid element's corner.
    grid.GridSelected += GridUsingControl_GridSelected;

    // Subscribing on the event that will occurs when any of the
    // grid's border will selected.
    grid.BorderSelected += GridUsingControl_BorderSelected;
}
```

The code below provides an example of handlers with explanations of their purposes.
```
/// <summary>
/// Set a new data to UI element. 
/// </summary>
/// <param name="x">An X coordinate of a data element.</param>
/// <param name="y">An Y coordinate of a data element.</param>
/// <returns>An instiniated element.</returns>
public UIElement UpdateDataElementHandler(int x, int y)
{
    // Instiniate an UI element suitable for the source
    // data by [x,y] coords.
}

/// <summary>
/// Ocures when block's grid will selected.
/// </summary>
/// <param name="obj">A selected grid element.</param>
private void SeatsBlock_GridSelected(SelectableGrid obj)
{  
    // Do what you need to handle the entire data.
}

/// <summary>
/// Occurs whwn any active border will selected.
/// </summary>
/// <param name="arg1">The grid that is a parent for a selected border.</param>
/// <param name="arg2">A selected border.</param>
private void SeatsBlock_BorderSelected(
                   SelectableGrid arg1, 
                   SelectableGrid.ActiveBorder arg2)
{
   // There you can add a code that will modify 
   // a source array by adding a new row/column.
}
```