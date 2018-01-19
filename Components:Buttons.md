## Description

Variations on Material Design buttons.

## Element

### Regular Button

```handlebars
{{mdl-button flat=[true|false]            # make the button flat; default is raised
             click=(action "clicked")     # [optional] action called when button clicked
             colored=[true|false]         # [optional] the button is colored
             color=[primary|accent]       # [optional] the button color 
}}
```

### Icon Button

```handlebars
{{mdl-icon-button [icon]                     # name of the material icon
                  click=(action "clicked")   # [optional] action called when button clicked
                  mini=[true|false]          # [optional] minifies the button
                  colored=[true|false]       # [optional] the button is colored
                  color=[primary|accent]     # [optional] the button color
}}
```

### Floating Action Button

```handlebars
{{mdl-fab click=(action "clicked")   # [optional] action called when button clicked
          mini=[true|false]          # [optional] minifies the button
          colored=[true|false]       # [optional] button is colored
          color=[primary|accent]     # [optional] button color
}}
```

## Usage


## Additional Resources

* https://getmdl.io/components/index.html#buttons-section