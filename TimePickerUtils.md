## TimePickerUtils constructors
### `TimePickerUtils(TextInputEditText dateView, @NonNull AppCompatActivity activity)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`AppCompatActivity activity`_ - current activity
### `TimePickerUtils(TextInputEditText dateView, @NonNull Fragment fragment)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`Fragment fragment`_ - current fragment
### `TimePickerUtils(TextInputEditText dateView, int timePickerStyle, @NonNull AppCompatActivity activity)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`int datePickerStyle`_ - id of style resource that will be attached to DatePickerDialog<br/>
* _`AppCompatActivity activity`_ - current activity
### `TimePickerUtils(TextInputEditText dateView, int timePickerStyle, @NonNull Fragment fragment)`
Parameters:<br/>
* _`TextInputEditText dateView`_ - view to which DatePicker listener will be attached<br/>
* _`int datePickerStyle`_ - id of style resource that will be attached to DatePickerDialog<br/>
* _`Fragment fragment`_ - current fragment

## Public methods
###  `public void showTimePicker(TimePickerDialog.OnTimeSetListener timeSetListener, boolean show24Hours)`
Initializes and shows TimePickerDialog<br/>
Parameters:<br/>
* _`TimePickerDialog.OnTimeSetListener timeSetListener`_ - TimePickerDialog.OnTimeSetListener listener that will be used to set the time<br/>
* _`boolean show24Hours`_ - true if 24 hours format should be used<br/>
Method throws an error if dialog can't be shown
### `public TimePickerDialog.OnTimeSetListener loadTimePickerListener()`
Initializes TimePickerDialog.OnTimeSetListener listener that can be used to set the time.<br/>