# Remarks
The interface that must be implemented by every `Control` that will be used by autolayout handler.
Defining the `OnLayout` method that will be called by the handler to configure the control relative to the shared arguments.

* The shared `LayoutLayer` can be changed to the new one if the control affecting layout groups.
* Normaly `OnLayout` receiving the `UIDescriptor` and `MemberInfo` like arguments.

# Links
### Projects

### Relative pages
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)
* [Controls overview](https://github.com/ElbyFross/wpf-handler/wiki/New-controls-overview)
* [A custom controls](https://github.com/ElbyFross/wpf-handler/wiki/Creating-a-custom-control)