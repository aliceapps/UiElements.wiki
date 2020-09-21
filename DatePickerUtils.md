## DatePickerUtils constructors
###  `DatePickerUtils(@NonNull TextInputEditText dateView, @NonNull AppCompatActivity activity)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`AppCompatActivity activity`_ - current activity
### `DatePickerUtils(@NonNull TextInputEditText dateView, @NonNull Fragment fragment)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`Fragment fragment`_ - current fragment
### `DatePickerUtils(TextInputEditText dateView, int datePickerStyle, @NonNull AppCompatActivity activity)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`int datePickerStyle`_ - id of style resource that will be attached to DatePickerDialog<br/>
* _`AppCompatActivity activity`_ - current activity
### `DatePickerUtils(TextInputEditText dateView, int datePickerStyle, @NonNull Fragment fragment)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`int datePickerStyle`_ - id of style resource that will be attached to DatePickerDialog<br/>
* _`Fragment fragment`_ - current fragment

## Public methods
###  `public void showDatePicker(final DatePickerDialog.OnDateSetListener datePickerListener)`
Initializes and shows DatePickerDialog<br/>
Parameters:<br/>
* _`DatePickerDialog.OnDateSetListener datePickerListener`_ - DatePickerDialog.OnDateSetListener listener that will be used to set the date<br/>
Method throws an error if dialog can't be shown
### `public DatePickerDialog.OnDateSetListener loadDatePickerListener()`
Initializes DatePickerDialog.OnDateSetListener listener that can be used to set the date.<br/>

## Style examples
### Spinner format
`<style name="DatePickerSpinner" parent="Theme.AppCompat.Light.Dialog">`<br/>
        `<item name="android:background">@color/colorLight</item>`<br/>
        `<item name="android:datePickerStyle">@style/PickerSpinnerStyle</item>`<br/>
        `<item name="colorAccent">@color/colorAccentDark</item>`<br/>
        `<item name="android:windowNoTitle">true</item>`<br/>
        `<item name="android:windowFullscreen">false</item>`<br/>
        `<item name="android:textColor">@color/colorAccentDark</item>`<br/>
        `<item name="android:textStyle">bold</item>`<br/>
        `<item name="android:editTextStyle">@style/PickerEditText</item>`<br/>
        `<item name="android:colorControlNormal" tools:targetApi="lollipop">@color/colorAccent</item>`<br/>
        `<item name="android:buttonBarNegativeButtonStyle">@style/ButtonTheme</item>`<br/>
        `<item name="android:buttonBarPositiveButtonStyle">@style/ButtonTheme</item>`<br/>
    `</style>`
## Calendar format
`<style name="DatePickerCalendar" parent="Theme.AppCompat.Light.Dialog">`<br/>
        `<item name="colorAccent">@color/colorAccent</item>`<br/>
        `<item name="colorControlActivated">@color/colorAccent</item>`<br/>
        `<item name="android:textColorPrimary">@color/colorPrimaryDark</item>`<br/>
        `<item name="android:textColorSecondary">@color/colorPrimary</item>`<br/>
        `<item name="android:buttonBarNegativeButtonStyle">@style/ButtonTheme</item>`<br/>
        `<item name="android:buttonBarPositiveButtonStyle">@style/ButtonTheme</item>`<br/>
    `</style>`