## Description

Modal windows for dedicated user input.

## Element

```handlebars
{{mdl-dialog show=[property]               # Triggers showing of the dialog
             title=[string]                # [optional] Title of dialog
             positive=[action]             # [optional] Action invoked when positive button clicked
             positiveText=[true|false]     # [optional] Positive button text 
             neutral=[action]              # [optional] Action invoked when neutral button clicked
             neutralText=[true|false]      # [optional] Neutral button text
             negative=[action]             # [optional] Action invoked when negative button clicked
             negativeText=[true|false]     # [optional] Negative button text
             close=[action]                # [optional] Action invoked when dialog closed
}}
```

## Usage

```handlebars
{{#mdl-badge value=4}}Number{{/mdl-badge}}
```
## Additional Resources

* https://getmdl.io/components/index.html#badges-section