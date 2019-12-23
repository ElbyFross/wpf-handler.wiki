# Remarks
The **WPFH** has build-in feature for managing plugins that allow you and your customers add new features without .

# Example
In the following example we will create a main application that will manage plugins and add a simple plugin via dll.

### Main app
That part of example shows a base steps for creating a plugin-based application powered by **WPFH** built-in features.

1. At first create a `WPF App (.Net framwork)` project and add a reference to a `WpfHandler.dll`.
2. Now we going to a `MainWindow.xaml` that was auto created by an IDE.
3. Declare a namespace to an autolayout controls in the Window header by adding a`xmlns:controls="clr-namespace:WpfHandler.UI.Controls;assembly=WpfHandler"` line. Now you could use a part of controls distibuting via **WPFH**.
4. Add the `CatalogView` to the window's body. Define a name that allow to access the catalog from the code behind.
Note that by default the label of the catalog buttons has a `White` color and can be invisible on a default white background. Use `Foreground` property to change it.
#### XAML
```
<controls:CatalogView x:Name="catalogView" Background="#00171F"/>
```
5. Add a `Panel` element named `canvas`. That element will be used by plugins handler as a view for plugins content.
#### XAML
```
<Grid x:Name="canvas" Grid.Column="1"/>
```
6. Going to the `MainWindow.xaml.cs` that is a code behinde source for the `MainWindow.xaml`.

# Links
#### Projects
* [Plugin examples](https://github.com/ElbyFross/wpf-handler/tree/master/Examples/Plugins)
