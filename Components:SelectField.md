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
{{mdl-selectfield options=classifications 
                  change=(action (mut classficiation) value="target.value")
}}
```

The select field above will get its options from the `classifications` variable in
the controller/component. It will update the `classification` variable in the controller/component
when the user makes their selection.

### Options Format

The `options` attribute is an array of objects. Each object in the array
represents an option that the user can select. The `option` object has
the expected structure.

```javascript
{
  value: [string]      // Value of the option
  text: [string]       // Text displayed for the option
  disabled: [Boolean]  // [optional] The option is disabled
}
``` 

Here is an example options for the `{{mdl-selectfield}}` example above.

```javascript
classifications: [
  {value: 'freshman', text: 'Freshman'},
  {value: 'sophomore', text: 'Sophomore', disabled: true},
  {value: 'junior', text: 'Junior'},
  {value: 'senior', text: 'Senior'}
]
```

Lastly, the `options` can be a computed value.
