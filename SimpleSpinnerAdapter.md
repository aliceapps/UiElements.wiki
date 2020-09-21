## Available SimpleSpinnerAdapter constructors
### `public SimpleSpinnerAdapter(@NonNull Context context, int entries, int values)`
Parameters:<br/>
* context - current context
* entries - entries that Spinner shows
* values - values that will be stored in the database<p>
### `public SimpleSpinnerAdapter(@NonNull Context context, int entries, int values, int textViewResourceId)`
Parameters:<br/>
* context - current context
* entries - entries that Spinner shows
* values - values that will be stored in the database
* textViewResourceId - layout ID for spinner adapter
### `SimpleSpinnerAdapter(@NonNull Context context, @NonNull CharSequence[] entries, @NonNull CharSequence[] values, int textViewResourceId)`
Parameters:<br/>
* context - current context
* entries - entries that Spinner shows
* values - values that will be stored in the database
* textViewResourceId - layout ID for spinner adapter
## Public functions
### `public CharSequence[] getValues()`
Returns array of values that correspond dropdown entries
### `public CharSequence getValue(int position)`
Returns value of currently selected entry<br/>
Parameters:<br/>
* position - currently selected position