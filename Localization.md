# How it work
### The logic schema
`Lable` **<** `GUIContent` **<** `A loaded ".lang." resource dictionary` **<** `Localization files`

* **Lable** - a control that implements `WpfHandler.UI.Controls.ILable` interface.
* **GUIContent** - an instance of the `WpfHandler.UI.GUIContent` class that contains localization code forwarding to resource with localized lable content.
* **.lang. resource dictionary** - 


# Example
### XAML

### The code behinde

* Creating GUI content.
* Adding the title that will displayed in case if localization key not found via loaded.
* Adding the key that will be looking into the loaded dictionaries.




    var content = new GUIContent(){ DefaultTitle = "Native title",  TitleLocalizationResourseKey = "localizedLableCustomKey" };
    
     content.BindToLable(localizedButton); // Binding the content to the button's lable.

     LocalizationHandler.LoadDictionaries(        
         new System.Globalization.CultureInfo("en-US"),  // Request english localization as prior.       
         new System.Globalization.CultureInfo("ru-RU")); // Request russian localization as secondary in case if english not found. 
  

### Localiztion files

#### English
#### Russian

# Links