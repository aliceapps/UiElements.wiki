## How to implement
It's possible to initialize **SimpleSpinnerAdapter** programmatically.<br/>
Example:<br/>
`SimpleSpinnerAdapter adapterEntries = new SimpleSpinnerAdapter(context, entries, values, layoutId);`<br/>
`adapterEntries.setDropDownViewResource(layoutId);`<br/>
`setAdapter(adapterEntries);`

## Available SimpleSpinnerAdapter constructors
### `SimpleSpinnerAdapter(@NonNull Context context, int entries, int values)`
Parameters:<br/>
* _`Context context`_ - current context
* _`int entries`_ - id of string-array that contains entries for adapter
* _`int values`_ - id of string-array that contains values for adapter
### `SimpleSpinnerAdapter(@NonNull Context context, int entries, int values, int textViewResourceId)`
Parameters:<br/>
* _`Context context`_ - current context
* _`int entries`_ - id of string-array that contains entries for adapter
* _`int values`_ - id of string-array that contains values for adapter
* _`int textViewResourceId`_ - layout ID for spinner adapter
### `SimpleSpinnerAdapter(@NonNull Context context, @NonNull CharSequence[] entries, @NonNull CharSequence[] values, int textViewResourceId)`
Parameters:<br/>
* _`Context context`_ - current context
* _`CharSequence[] entries`_ - array that contains entries for adapter
* _`CharSequence[] values`_ - array that contains values for adapter
* _`int textViewResourceId`_ - layout ID for spinner adapter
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