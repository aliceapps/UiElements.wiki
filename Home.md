### Current version: 1.1
UI Elements library contains several custom views and helper classes <br/>
### Currently implemented views:
* SimpleSpinnerView
* ImageSpinnerView
Currently implemented classes:
* SimpleSpinnerAdapter
* ImageSpinnerAdapter
* DatePickerUtils
* TimePickerUtils

## How to implement
### SimpleSpinnerView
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
### ImageSpinnerView
**ImageSpinnerView** provides custom `Spinner` view that allows to show list of String entries (labels) with images and automatically convert them to values that can be save in database.<br/>
To implement **ImageSpinnerView** in your layout add the following code:<br/>
          `<com.aliceapps.uielements.spinners.ImageSpinnerView`<br/>
                `android:entries="@array/entries"`<br/>
                `app:image_spinner_values="@array/values"`<br/>
`app:image_spinner_item_layout="@layout/item_layout"`<br/>
`app:image_spinner_images="@array/images"`<br/>
                `app:image_spinner_selected_value="@={simpleSelectedValue.valueString}" />`<br/><br/>
Attributes:<br/>
`android:entries` - array of entries (labels)<br/>
`app:image_spinner_values` - array of values that will be save in database<br/>
`app:image_spinner_selected_value` - can be used for two-way data binding<br/>
`app:image_spinner_images` - array of images that will be visible in dropdown<br/>
`app:image_spinner_item_layout` - layout that will be used in dropdown<br/>
## How to install the library
Add the dependency<br/>
`dependencies {`<br/>
`implementation 'io.github.aliceapps:ui-elements:Tag'`<br/>
`}`