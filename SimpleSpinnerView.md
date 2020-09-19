**SimpleSpinnerView** provides custom `Spinner` view that allows to show list of String entries (labels) and automatically convert them to values that can be save in database.<br/>
To implement **SimpleSpinnerView** in your layout add the following code:<br/>
          `<com.aliceapps.uielements.spinners.SimpleSpinnerView`<br/>
                `android:entries="@array/entries"`<br/>
                `app:simple_spinner_values="@array/values"`<br/>
`app:simple_spinner_item_layout="@layout/item_layout"`<br/>
                `app:simple_spinner_selected_value="@={simpleSelectedValue.valueString}" />`<br/><br/>
Attributes:<br/>
`android:entries` - array of entries (labels)<br/>
`app:simple_spinner_values` - array of values that will be save in database<br/>
`app:simple_spinner_selected_value` - can be used for two-way data binding<br/>
`app:simple_spinner_item_layout` - layout that will be used in dropdown<br/>