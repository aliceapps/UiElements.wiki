**RecyclerViewBinding** provides custom attributes and BindingAdapters that can be used for 2-way data binding.
## How to implement
Example:<br/>
`<androidx.recyclerview.widget.RecyclerView`<br/>
                `android:id="@+id/categoryList"`<br/>
                `android:layout_width="0dp"`<br/>
                `android:layout_height="0dp"`<br/>
                `app:adapter="@{adapter}"`<br/>
                `app:decoration="@{decoration}"`<br/>
                `app:layout_constraintBottom_toBottomOf="parent"`<br/>
                `app:layout_constraintLeft_toLeftOf="parent"`<br/>
                `app:layout_constraintRight_toRightOf="parent"`<br/>
                `app:layout_constraintTop_toTopOf="parent"/>`<br/>

## Attributes:
_`app:adapter`_ - `RecyclerView.Adapter<?>` adapter that will be used in `RecyclerView`<br/>
_`app:decoration`_ - `RecyclerView.ItemDecoration` decoration that will be used in `RecyclerView` if needed