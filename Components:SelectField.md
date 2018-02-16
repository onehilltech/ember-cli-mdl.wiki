## Description

Dropdown select input field.

## Element

```handlebars
{{mdl-selectfield options=[options]                                       # Array of options
                  change=(action (mut [variable]) value="target.value")   # Capture the selected value
                  fullWidth=[true|false]                                  # [optional] Full width of parent 
                  label=[string]                                          # [optional] Label for the input
                  floatingLabel=[true|false]                              # [optional] Label floats above input
}}
```

## Usage

```handlebars
{{mdl-selectfield options=classifications change=(action (mut classficiation) value="target.value")}}
```

The select field above will get its options from the `classifications` variable in
the controller/component. It will update the `classification` variable in the controller/component
when the user makes their selection.

##