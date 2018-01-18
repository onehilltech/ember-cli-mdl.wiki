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
{{#mdl-dialog show=confirm
              title="Are you sure?"
              positive=(action "agree")
              positiveText="Yes"
              negativeText="No"}}
  <p>Allowing us to collect data will let us get you the information you want faster.</p>
{{/mdl-dialog}}
```

## Implementation Details

### Action return value

The return value for the action attached to the positive, neutral, or negative attribute
can be either `true`, `false`, or a `Promise`. If the return value for the action is `true`,
then the dialog will close. If the return value is `false`, then the dialog will not close.
Lastly, if the return value is a `Promise`, the `Promise` settlement will determine if the
dialog will close or remain open.

## Additional Resources

* https://getmdl.io/components/index.html#dialog-section