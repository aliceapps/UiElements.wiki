**AutoCompleteBinding** provides custom attribute and `BindingAdapters` that can be used for 2-way data binding.
### Attributes:
_`android:entries`_ - list of entries that will be used for autocomplete. Can be **`List<String>`** or **`Maybe<List<String>>`**<br/>
_`app:entries_layout`_ - resource ID of layout that will be used to show autocomplete options. If no layout specified _`android.R.layout.simple_list_item_1`_ will be used. 