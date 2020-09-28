**TimeEditText** extends `AppCompatEditText` and provides EditText with built-in _`TimePickerDialog`_.

### How to implement
Use the following example:<br/>
`<com.aliceapps.uielements.datetimepickers.TimeEditText`<br/>
`android:id="@+id/TimeEditText"`<br/>
`android:text="@={BindingConverters.dateToString(simpleSelectedValue.dateField)}"`<br/>
`android:datePickerDialogTheme="@style/dialogTheme"`<br/>
`app:use24HourFormat="true"`<br/>
`android:layout_width="0dp"`<br/>
`android:layout_height="wrap_content"`<br/>
`android:layout_marginStart="16dp"`<br/>
`android:layout_marginTop="16dp"`<br/>
`android:layout_marginEnd="16dp"/>`<br/>

### Attributes
_`android:datePickerDialogTheme`_ - is used to set up custom theme in DatePickerDialog<br/>
_`app:use24HourFormat`_ - controls which type of TimePicker will be opened 12 or 24- hours.

### Data binding
In order to bind view with a variable you can use _`android:text`_ attribute.<br/>
It's also recommended to use _`BindingConverters.dateToString(Date date)`_ to convert between **Date** and **String** types.