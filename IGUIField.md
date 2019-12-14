# Remarks 
The interface that standardize bridging the UI to the code behind.

* Use `IGUIField.Value` to change or get the value of a control that implements `IGUIField` interface.
* Handle the `IGUIField.ValueChanged` event to respond when the user changes a control's value.
* In case if control with implemented `IGUIField` interface been instiniated by autolayout handler then normaly you can get access to the binded member via `IGUIField.BindedMember`.
* All the members bridging the types to the controls in the autolayout handler must implement `IGUIField` interface.

# Controls that implement IGUIField
* [FlatTextBox](https://github.com/ElbyFross/wpf-handler/wiki/FlatTextBox)
* [FlatPasswordBox](https://github.com/ElbyFross/wpf-handler/wiki/FlatPasswordBox)
* [FlatTogglesGroup](https://github.com/ElbyFross/wpf-handler/wiki/FlatTogglesGroup)
* [AutoCollection](https://github.com/ElbyFross/wpf-handler/wiki/AutoCollection)
* [Header](https://github.com/ElbyFross/wpf-handler/wiki/Header)

# Links
### Related pages
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)
* [Controls overview](https://github.com/ElbyFross/wpf-handler/wiki/New-controls-overview)
