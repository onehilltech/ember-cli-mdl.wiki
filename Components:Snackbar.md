## Description

Transient popup notifications.

## Element

```handlebars
{{mdl-snackbar message=[string]       # Message to display
               action=[action]        # [optional] Action called when clicked
               actionText=[string]    # [optional] Text for the action
}}
```

## Usage

```handlebars
{{mdl-snackbar message="Your message has been deleted." 
               action=(action "undo")
               actionText="Undo"}}
```

## Additional Resources

* https://getmdl.io/components/index.html#snackbar-section
