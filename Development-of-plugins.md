# Remarks
The **WPFH** has build-in feature for managing plugins that allow you and your customers add new features without .

# Example
In the following example we will create a main application that will manage plugins and add a simple plugin via dll.

## Main app
That part of example shows a base steps for creating a plugin-based application powered by **WPFH** built-in features.

1. At first create a `WPF App (.Net framwork)` project and add a reference to a `WpfHandler.dll`.
2. Now we going to a `MainWindow.xaml` that was auto created by an IDE.
3. Declare a namespace to an autolayout controls in the Window header by adding a `xmlns:controls="clr-namespace:WpfHandler.UI.Controls;assembly=WpfHandler"` line. Now you could use a part of controls distibuting via **WPFH**.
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
7. Add a reference to a `UniformDataOperator.dll` to your project. 
8. In the `MainWindow` constructor add the following code before the `InitializeComponent();` line.
#### C#
```
// Loading assemblies for a plugins directory.
UniformDataOperator.AssembliesManagement.AssembliesHandler.LoadAssemblies(
          AppDomain.CurrentDomain.BaseDirectory + "plugins\\");

// Looking for replaced types that could be used by handlers.
UniformDataOperator.AssembliesManagement.Modifiers.TypeReplacer.RescanAssemblies();
```
9. Subscribe on the `Loaded` event into the constructor.
#### C#
```
Loaded += MainWindow_Loaded;           
```
10. Add the handler for loaded event. Here we will start the first loaded plugin on handle an occured exception.
```
private void MainWindow_Loaded(object sender, RoutedEventArgs e)
{
    try
    {
        // Starting a first plugin.
        catalogView.StartPlugin(0);
    }
    catch (IndexOutOfRangeException)
    {
        MessageBox.Show("Plugins not found.");
    }
    catch (Exception ex)
    {
        MessageBox.Show("First plugin caused exception.\n\nDetails:\n" + ex.Message);
    }
}
```

Now your main app has a `CatalogView` that will show a formatted list of all loaded plugins and a canvas control that will shows a plugin content.


## Example plugin

# Links
#### Projects
* [Plugin examples](https://github.com/ElbyFross/wpf-handler/tree/master/Examples/Plugins)
