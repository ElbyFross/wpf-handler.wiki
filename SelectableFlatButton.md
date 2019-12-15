# Remarks
The complex control that extend the `FlatButton` control by new features.

* The button contol that provides built-in animations and follow the common style of framework's controls.
* Implements the `ISelectableControl` interface that allow to manage the control's veiw relative to the current status. And get\change the status from the code behind or via UI.
* The SelectableFlatButton instances auto registering into the system into by the `Group` parameter. Elements from the same group can affect each other.
* You should enable `MultiSelection` parameter to allow selection of some elements from the group.
* Implements the `ILable` interface that allow to be dynamically localized by binding to the `GUIContent`.
* Handle the SelectableFlatButton.Click event to respond when the user clicks a SelectableFlatButton.

For more details look on the [FlatButton](https://github.com/ElbyFross/wpf-handler/wiki/FlatButton) control.

# Links
#### Relative pages
* [FlatTogglesGroup](https://github.com/ElbyFross/wpf-handler/wiki/FlatTogglesGroup)
* [FlatButton](https://github.com/ElbyFross/wpf-handler/wiki/FlatButton)
* [Localization](https://github.com/ElbyFross/wpf-handler/wiki/Localization)