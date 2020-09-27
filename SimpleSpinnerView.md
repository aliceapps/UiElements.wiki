**SimpleSpinnerView** provides custom `Spinner` view that allows to show list of String entries (labels) and automatically convert them to values that can be save in database.<br/>
To implement **SimpleSpinnerView** in your layout add the following code:<br/>
          `<com.aliceapps.uielements.spinners.SimpleSpinnerView`<br/>
                `android:entries="@array/entries"`<br/>
                `app:simple_spinner_values="@array/values"`<br/>
`app:simple_spinner_item_layout="@layout/item_layout"`<br/>
                `app:simple_spinner_selected_value="@={simpleSelectedValue.valueString}" />`<br/><br/>
**Attributes**:<br/>
`android:entries` - array of entries (labels)<br/>
`app:simple_spinner_values` - array of values that will be save in database<br/>
`app:simple_spinner_selected_value` - can be used for two-way data binding<br/>
`app:simple_spinner_item_layout` - layout that will be used in dropdown<br/>

If custom `app:simple_spinner_item_layout` is specified it must contain `TextView` with **`@+id/spinner_text`** id.<br/>
Example:<br/>
`<TextView xmlns:android="http://schemas.android.com/apk/res/android"`<br/>
    `android:id="@+id/spinner_text"`<br/>
    `android:layout_width="match_parent"`<br/>
    `android:layout_height="wrap_content"`<br/>
    `android:gravity="start"`<br/>
    `android:padding="5dip"`<br/>
    `android:textColor="@color/colorText"`<br/>
    `android:textSize="16sp" />`<br/>