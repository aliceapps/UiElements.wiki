## Available SimpleSpinnerAdapter constructors
### `public SimpleSpinnerAdapter(@NonNull Context context, int entries, int values)`
Parameters:<br/>
* context - current context
* entries - id of string-array that contains entries for adapter
* values - id of string-array that contains values for adapter
### `public SimpleSpinnerAdapter(@NonNull Context context, int entries, int values, int textViewResourceId)`
Parameters:<br/>
* context - current context
* entries - id of string-array that contains entries for adapter
* values - id of string-array that contains values for adapter
* textViewResourceId - layout ID for spinner adapter
### `SimpleSpinnerAdapter(@NonNull Context context, @NonNull CharSequence[] entries, @NonNull CharSequence[] values, int textViewResourceId)`
Parameters:<br/>
* context - current context
* entries - array that contains entries for adapter
* values - array that contains values for adapter
* textViewResourceId - layout ID for spinner adapter
## Public functions
### `public CharSequence[] getValues()`
Returns array of values that correspond dropdown entries
### `public CharSequence getValue(int position)`
Returns value of currently selected entry<br/>
Parameters:<br/>
* position - currently selected position
## Resources
### Entries resource example
`<string-array name="gender">`<br/>
    `<item>Male</item>`<br/>
    `<item>Female</item>`<br/>
`</string-array>`
### Values resource example
`<string-array name="gender">`<br/>
    `<item>_male</item>`<br/>
    `<item>_female</item>`<br/>
`</string-array>`