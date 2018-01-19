## Description

Variations on Material Design buttons.

## Element

### Regular Button

```handlebars
{{mdl-button flat=[true|false]            # make the button flat; default is raised
             click=(action "clicked")     # [optional] action called when button clicked
             color=[primary|accent]       # [optional] button color; default is primary
             colored=[true|false]         # [optional] automatically select primary or accent
}}
```

### Icon Button

```handlebars
{{mdl-icon-button [icon]                     # name of the material icon
                  click=(action "clicked")   # [optional] action called when button clicked
                  mini=[true|false]          # [optional] minifies the button
                  color=[primary|accent]     # [optional] button color; default is primary
                  colored=[true|false]       # [optional] automatically select primary or accent
}}
```

### Floating Action Button

```handlebars
{{mdl-fab click=(action "clicked")   # [optional] action called when button clicked
          mini=[true|false]          # [optional] minifies the button
          color=[primary|accent]     # [optional] button color; default is primary
          colored=[true|false]       # [optional] automatically select primary or accent
}}
```

## Usage

### Regular Button

```handlebars
{{#mdl-button click=(action "next") colored=true}}Next{{/mdl-button}}
```

### Floating Action Button

```handlebars
{{#mdl-fab click=(action "next") color="accent"}}{{mdl-icon "add"}}{{/mdl-fab}}
```

### Icon Button

```handlebars
{{mdl-icon-button "mood" mini=true click=(action "toggleMood")}}
```

## Additional Resources

* https://getmdl.io/components/index.html#buttons-section