# How it work
### The logic schema
`Lable` **<** `GUIContent` **<** `A loaded ".lang." resource dictionary` **<** `Localization files`

* **Lable** - a control that implements `WpfHandler.UI.Controls.ILable` interface.
* **GUIContent** - an instance of the `WpfHandler.UI.GUIContent` class that contains localization code forwarding to resource with localized lable content.
* **.lang. resource dictionary** - 


# Example
### XAML

### The code behind

1. Creating GUI content.
2. Adding the title that will displayed in case if localization key not found via loaded.
3. Adding the key that will be looking into the loaded dictionaries.
```
var content = new GUIContent(){ 
    DefaultTitle = "Native title", 
    TitleLocalizationResourseKey = "localizedLableCustomKey" };
```

4. Binding the content to the button's lable.
```
content.BindToLable(localizedButton);  
```

5. Requesting english `"en-US"` localization as prior and russian `"ru-RU"` localization as secondary in case if english not found. 
(You can you any culture code available for the CultureInfo)
```
LocalizationHandler.LoadDictionaries(        
    new CultureInfo("en-US"),
    new CultureInfo("ru-RU")); 
```
  

### Localiztion files

#### English
#### Russian

# Links