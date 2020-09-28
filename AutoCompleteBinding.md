**AutoCompleteBinding** provides custom attribute and `BindingAdapters` that can be used for 2-way data binding.
### How to implement
Example:<br/>
`<AutoCompleteTextView`<br/>
                    `android:id="@+id/autoCompleteTextView"`<br/>
                    `android:layout_width="match_parent"`<br/>
                    `android:layout_height="wrap_content"`<br/>
                    `android:layout_weight="1"`<br/>
                    `android:entries="@{simpleSelectedValue.result}"`<br/>
                    `android:hint="AutoCompleteTextView"`<br/>
                    `app:entries_layout="@{@layout/simple_spinner}" />`<br/>
### Attributes:
_`android:entries`_ - list of entries that will be used for autocomplete. Can be **`List<String>`** or **`Maybe<List<String>>`**<br/>
_`app:entries_layout`_ - resource ID of layout that will be used to show autocomplete options. If no layout specified _`android.R.layout.simple_list_item_1`_ will be used. 