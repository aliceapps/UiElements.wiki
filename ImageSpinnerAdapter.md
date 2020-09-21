## Available ImageSpinnerAdapter constructors
### ImageSpinnerAdapter(@NonNull Context context, int entries, int values, int images)
Parameters:<br/>
* context - current context
* entries - id of string-array that contains entries for adapter
* values - id of string-array that contains values for adapter
* images - id of integer-array that contains image resources for adapter
### ImageSpinnerAdapter(@NonNull Context context, int entries, int values, int textViewResourceId, List<Integer> images)
Parameters:<br/>
* context - current context
* entries - id of string-array that contains entries for adapter
* values - id of string-array that contains values for adapter
* textViewResourceId - layout ID for spinner adapter
* images - list of image resources for adapter
### ImageSpinnerAdapter(@NonNull Context context, int entries, int values, int textViewResourceId, int imagesResource)
Parameters:<br/>
* context - current context
* entries - id of string-array that contains entries for adapter
* values - id of string-array that contains values for adapter
* textViewResourceId - layout ID for spinner adapter
* imagesResource - id of integer-array that contains image resources for adapter
### ImageSpinnerAdapter(@NonNull Context context, CharSequence[] entries, CharSequence[] values, int textViewResourceId, int imagesResource)
Parameters:<br/>
* context - current context
* entries - array that contains entries for adapter
* values - array that contains values for adapter
* textViewResourceId - layout ID for spinner adapter
* imagesResource - id of integer-array that contains image resources for adapter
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
### Images resource example
`<integer-array name="pet_images">`<br/>
        `<item>@drawable/male</item>`<br/>
        `<item>@drawable/female</item>`<br/>
    `</integer-array>`