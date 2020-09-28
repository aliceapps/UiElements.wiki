## How to implement
It's possible to initialize ImageSpinnerAdapter programmatically.<br/>
Example:<br/>
`ImageSpinnerAdapter adapterEntries = new ImageSpinnerAdapter(context, entries, values, layoutId, imagesId);`<br/>
`adapterEntries.setDropDownViewResource(layoutId);`<br/>
`setAdapter(adapterEntries);`

## Available ImageSpinnerAdapter constructors
### `ImageSpinnerAdapter(@NonNull Context context, int entries, int values, int images)`
Parameters:<br/>
* _`Context context`_ - current context
* _`int entries`_ - id of string-array that contains entries for adapter
* _`int values`_ - id of string-array that contains values for adapter
* _`int images`_ - id of integer-array that contains image resources for adapter
### `ImageSpinnerAdapter(@NonNull Context context, int entries, int values, int textViewResourceId, List<Integer> images)`
Parameters:<br/>
* _`Context context`_ - current context
* _`int entries`_ - id of string-array that contains entries for adapter
* _`int values`_ - id of string-array that contains values for adapter
* _`int textViewResourceId`_ - layout ID for spinner adapter
* _`int images`_ - list of image resources for adapter
### `ImageSpinnerAdapter(@NonNull Context context, int entries, int values, int textViewResourceId, int images)`
Parameters:<br/>
* _`Context context`_ - current context
* _`int entries`_ - id of string-array that contains entries for adapter
* _`int values`_ - id of string-array that contains values for adapter
* _`int textViewResourceId`_ - layout ID for spinner adapter
* _`int images`_ - id of integer-array that contains image resources for adapter
### `ImageSpinnerAdapter(@NonNull Context context, CharSequence[] entries, CharSequence[] values, int textViewResourceId, int images)`
Parameters:<br/>
* _`Context context`_ - current context
* _`CharSequence[] entries`_ - array that contains entries for adapter
* _`CharSequence[] values`_ - array that contains values for adapter
* _`int textViewResourceId`_ - layout ID for spinner adapter
* _`int images`_ - id of integer-array that contains image resources for adapter
## Public methods
### `public CharSequence[] getValues()`
Returns array of values that correspond dropdown entries
### `public CharSequence getValue(int position)`
Returns value of currently selected entry<br/>
Parameters:<br/>
* _`int position`_ - currently selected position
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
`<integer-array name="images">`<br/>
        `<item>@drawable/male</item>`<br/>
        `<item>@drawable/female</item>`<br/>
    `</integer-array>`