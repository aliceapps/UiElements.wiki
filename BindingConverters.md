**BindingConverters** are used to convert different types of data.
## How to implement
Example:<br/>
`<data>`<br/>
        `<import type="com.aliceapps.uielements.utility.BindingConverters"/>`<br/>
    `</data>`<br/><br/>
`<com.aliceapps.uielements.datetimepickers.DateEditText`<br/>
                `android:id="@+id/DateEditText"`<br/>
                `android:text="@={BindingConverters.dateToString(simpleSelectedValue.dateField)}"/>`<br/>

## Available converters
_`String dateToString(Date date)`_ - with inverse method for 2-way data binding<br/>
_`String doubleToString (Double value)`_ - with inverse method for 2-way data binding
