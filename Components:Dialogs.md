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
             closed=[action]               # [optional] Action invoked after dialog is closed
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

## Usage Details

### Canceling dialog close

Return `false` from a button action to prevent the dialog from closing after its 
corresponding button is pressed.

### Preventing dialog from closing during asynchronous actions

If the button action returns a `Promise`, then the dialog will not close until
the promise is settled. If the `Promise` is resolved, the the dialog will close.
If the `Promise` is rejected, then the dialog will remain open.

### Programmatically closing the dialog

The dialog can be closed programmatically by setting the `show` attribute to 
false. 

### Reseting the show attribute

When the dialog is closed, the `show` attribute is automatically set to `false`.

## Additional Resources

* https://getmdl.io/components/index.html#dialog-section