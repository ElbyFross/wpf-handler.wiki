# Remarks 
The complex UI control with standartized UI style that provides an API and feature for managing user registration via a clien app.

* Abble to manage some forms derived from a `FromDescriptor` abstact class. 
* Calls an `OnConfirm` handler and calls an `OnConfirmEvent` event for an every form when all forms filled and user pressing a Continue button.
* Calls an `OnCancel` handler and calls an `OnCancelEvent` event for an every form when user cancel regestration.
* By default binds two `FormDescriptor`: `DefaultRegistrationPanelDescriptor` and `AdvancedRegistrationPanelDescriptor`. For handle the default UI you should get the forms from the `RegistrationPanel.Forms` list and subscribe your event handler on an `OnConfirmEvent` and an `OnCancelEvent`. To prevent loading of the forms just set your own to the `RegistrationPanel.Forms` list.
* For define custom form descriptors as an UI source add the instances to the `Forms` property after instantiating of the `RegistrationPanel` but before the `Loaded` event. Otherwise `RegistrationPanel` will add the default ones.

# Links
### Projects
* [LogonScreenExample](https://github.com/ElbyFross/wpf-handler/tree/Examples/Examples/Controls%20using/LogonScreen)

### Relative pages
* [LogonScreen](https://github.com/ElbyFross/wpf-handler/wiki/LogonScreen)