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