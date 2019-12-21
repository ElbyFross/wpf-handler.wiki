# Remarks 
The complex UI control that manage a some sub controls. Follows a standardized common style of an UI.

* Handles a `LogonPanel` control.
* Handles a `ResistrationPanel` control.

# Example
In a following example we will add a login screen control to the window and bind the handlers to it.

#### XAML
```
<logon:LogonScreen Name="logonScreen" 
                   Grid.ColumnSpan="2"
                   LogonPanel_LoginCallback="LogonScreen_LogonPanel_LoginCallback"
                   LogonPanel_SingUpCallback="LogonScreen_LogonPanel_SingUpCallback"
                   RegPanel_FormsFilledEventHandler="LogonScreen_RegPanel_FormsFilledCallback"
                   RegPanel_CancelEventHandler="LogonScreen_RegPanel_CancelCallback"/>
```

Applying custom list of form descriptors to the registration panel into the constructor.
#### C#
```
// The control costructor.
public MainWindow()
{
    InitializeComponent();

    // Applying the FormDescriptor instances to the form.
    logonScreen.registrationPanel.Forms.Add(new SomeFormDescriptor0());
    logonScreen.registrationPanel.Forms.Add(new SomeFormDescriptor1());
    ...
    logonScreen.registrationPanel.Forms.Add(new SomeFormDescriptorN());
}
```

Adding the handlers for the routed event defined into the XAML.
```
// Occurs when user click on the Login (Enter) button.
private void LogonScreen_LogonPanel_LoginCallback(object sender, RoutedEventArgs e)
{
    // Do something to handle start logon process.
}
```
```
// Occurs when user slick on the SingUp button.
private void LogonScreen_LogonPanel_SingUpCallback(object sender, RoutedEventArgs e)
{
    // Hadling an UI before switching to the sign up forms.
}
```
```
// Occurs when user continue registration after filling the base form.
private void LogonScreen_RegPanel_FormsFilledCallback(object sender, RoutedEventArgs e)
{
    // Do something to handle the forms data.
}
```
```
// Occurs when user cancel registration.
private void LogonScreen_RegPanel_CancelCallback(object sender, RoutedEventArgs e)
{
    // Do something to handle the forms cancellation.
}
```

# Links
### Projects
* [LogonScreenExample](https://github.com/ElbyFross/wpf-handler/tree/Examples/Examples/Controls%20using/LogonScreen)

### Relative pages
* [RegistrationPanel](https://github.com/ElbyFross/wpf-handler/wiki/RegistrationPanel)
* [LogonPanel](https://github.com/ElbyFross/wpf-handler/wiki/LogonPanel)
* [UIDescriptor](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)