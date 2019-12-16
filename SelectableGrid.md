# Remarks
The complex control that provides an API and UI controls for grid management. The data handels by developer.

* Isn't a `IGUIField` and can't be used by a autolayout handler.
* Data filling must be provided through a delegate subscribed on the `OnElementIstiniation`. The SelectableGrid will call subscribers and request an `UIElement` relative to the coords. 

# Examples


#### XAML
```
<wpfHandler:SelectableGrid Name="seatsBlock" 
                           SelectedBorderBackground="{DynamicResource ResourceKey=highlightsBackgroundT2}"
                           SelectedGridBackground="{DynamicResource ResourceKey=highlightsBackgroundT1}"
                           CellSize="{Binding CellSize}"
                           CellsSpace="{Binding CellsSpace}"/>
```

#### C#
```
// An empty constructor.
public GridUsingControl()
{
    InitializeComponent();

    // Subscribe on data update events.
    seatsBlock.OnElementIstiniation += UpdateDataElementHandler;

    // Subscribing on the event when whole the grid will selected
    // by a click to the grid element's corner.
    seatsBlock.GridSelected += GridUsingControl_GridSelected;

    // Subscribing on the event that will occurs when any of the
    // grid's border will selected.
    seatsBlock.BorderSelected += GridUsingControl_BorderSelected;
}
```

```
/// <summary>
/// Set a new data to UI element. 
/// </summary>
/// <param name="x">X coordinate of data element.</param>
/// <param name="y">Y coordinate of data element.</param>
/// <returns>instiniated element.</returns>
public UIElement UpdateDataElementHandler(int x, int y)
{
    // Instiniate an UI element suitable for the source
    // data by [x,y] coords.
}
```

```
/// <summary>
/// Ocures when block's grid will selected.
/// </summary>
/// <param name="obj">A selected grid element.</param>
private void SeatsBlock_GridSelected(SelectableGrid obj)
{  
    // Do what you need to handle the entire data.
}
```

```
/// <summary>
/// Occurs whwn any active border will selected.
/// </summary>
/// <param name="arg1">The grid that is a parent for a selected border.</param>
/// <param name="arg2">A selected border.</param>
private void SeatsBlock_BorderSelected(SelectableGrid arg1, SelectableGrid.ActiveBorder arg2)
{
   // There you can add a code that will modify 
   // a source array by adding a new row/column.
}
```