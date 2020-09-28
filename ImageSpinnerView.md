**ImageSpinnerView** provides custom `Spinner` view that allows to show list of String entries (labels) with images and automatically convert them to values that can be save in database.<br/>
### How to implement
To implement **ImageSpinnerView** in your layout add the following code:<br/>
          `<com.aliceapps.uielements.spinners.ImageSpinnerView`<br/>
                `android:entries="@array/entries"`<br/>
                `app:spinner_values="@array/values"`<br/>
`app:spinner_item_layout="@layout/item_layout"`<br/>
`app:spinner_images="@array/images"`<br/>
                `app:spinner_selected_value="@={simpleSelectedValue.valueString}" />`<br/><br/>
### Attributes:
`android:entries` - array of entries (labels)<br/>
`app:spinner_values` - array of values that will be save in database<br/>
`app:spinner_selected_value` - can be used for two-way data binding<br/>
`app:spinner_images` - array of images that will be visible in dropdown<br/>
`app:spinner_item_layout` - layout that will be used in dropdown<br/>

### Data binding
In order to bind view with a variable you can use _`app:spinner_selected_value`_ attribute.