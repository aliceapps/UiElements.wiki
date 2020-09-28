### Current version: 1.2
UI Elements library contains several custom views and helper classes <br/>
### Currently implemented views:
* [SimpleSpinnerView](https://github.com/aliceapps/UiElements/wiki/SimpleSpinnerView)
* [ImageSpinnerView](https://github.com/aliceapps/UiElements/wiki/ImageSpinnerView)
* [DateEditText](https://github.com/aliceapps/UiElements/wiki/DateEditText)
* [TimeEditText](https://github.com/aliceapps/UiElements/wiki/TimeEditText)
### Currently implemented classes:
* [SimpleSpinnerAdapter](https://github.com/aliceapps/UiElements/wiki/SimpleSpinnerAdapter)
* [ImageSpinnerAdapter](https://github.com/aliceapps/UiElements/wiki/ImageSpinnerAdapter)
* [DatePickerUtils](https://github.com/aliceapps/UiElements/wiki/DatePickerUtils)
* [TimePickerUtils](https://github.com/aliceapps/UiElements/wiki/TimePickerUtils)
### Data Binding
* [RecyclerViewBinding](https://github.com/aliceapps/UiElements/wiki/RecyclerViewBinding)
* [AutoCompleteBinding](https://github.com/aliceapps/UiElements/wiki/AutoCompleteBinding)

## How to implement
### SimpleSpinnerView
**SimpleSpinnerView** provides custom `Spinner` view that allows to show list of String entries (labels) and automatically convert them to values that can be save in database.<br/>
To implement **SimpleSpinnerView** in your layout add the following code.<br/>
Example:<br/>
          `<com.aliceapps.uielements.spinners.SimpleSpinnerView`<br/>
                `android:entries="@array/entries"`<br/>
                `app:simple_spinner_values="@array/values"`<br/>
`app:simple_spinner_item_layout="@layout/item_layout"`<br/>
                `app:simple_spinner_selected_value="@={simpleSelectedValue.valueString}" />`<br/>
### ImageSpinnerView
**ImageSpinnerView** provides custom `Spinner` view that allows to show list of String entries (labels) with images and automatically convert them to values that can be save in database.<br/>
To implement **ImageSpinnerView** in your layout add the following code<br/>
Example:<br/>
          `<com.aliceapps.uielements.spinners.ImageSpinnerView`<br/>
                `android:entries="@array/entries"`<br/>
                `app:image_spinner_values="@array/values"`<br/>
`app:image_spinner_item_layout="@layout/item_layout"`<br/>
`app:image_spinner_images="@array/images"`<br/>
                `app:image_spinner_selected_value="@={simpleSelectedValue.valueString}" />`<br/>

### SimpleSpinnerAdapter
It's possible to initialize **SimpleSpinnerAdapter** programmatically.<br/>
Example:<br/>
`SimpleSpinnerAdapter adapterEntries = new SimpleSpinnerAdapter(context, entries, values, layoutId);`<br/>
`adapterEntries.setDropDownViewResource(layoutId);`<br/>
`setAdapter(adapterEntries);`

### ImageSpinnerAdapter
It's possible to initialize **ImageSpinnerAdapter** programmatically.<br/>
Example:<br/>
 `ImageSpinnerAdapter adapterEntries = new ImageSpinnerAdapter(context, entries, values, layoutId, imagesId);`<br/>
        `adapterEntries.setDropDownViewResource(layoutId);`<br/>
        `setAdapter(adapterEntries);`

### DatePickerUtils
Example:<br/>
`DatePickerUtils picker = new DatePickerUtils(dateField, R.style.DatePickerCalendar, this);`<br/>
        `final DatePickerDialog.OnDateSetListener datePickerListener = picker.loadDatePickerListener();`<br/>
        `dateField.setOnClickListener(view -> {`<br/>
            `try {`<br/>
                `picker.showDatePicker(datePickerListener);`<br/>
            `} catch (Throwable throwable) {`<br/>
                `throwable.printStackTrace();`<br/>
            `}`<br/>
        `});`

## How to install the library
Add the dependency<br/>
`dependencies {`<br/>
`implementation 'io.github.aliceapps:ui-elements:Tag'`<br/>
`}`