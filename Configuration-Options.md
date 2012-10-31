```javascript
defaults = {
    //Default sizes:
        rowHeight: 30,
        columnWidth: 100,
        headerRowHeight: 32,
        footerRowHeight: 55,
        filterRowHeight: 30,
        footerVisible: true, // showing the footer is enabled by default
        canSelectRows: true, // enable selections
        data: [], // the data you want to display
        columnDefs: undefined, // defitions of columns as an array [], if not defines columns are auto-generated.
        selectedItems: [], // array, if multi turned off will have only one item in array
        displaySelectionCheckbox: true, //toggles whether row selection check boxes appear
        selectWithCheckboxOnly: false, // set to true if you only want to be able to select with the checkbox
        useExternalFiltering: false,
        useExternalSorting: false,
        filterInfo: undefined, // holds filter information (fields, and filtering strings)
        sortInfo: undefined, // similar to filterInfo
        multiSelect: true, // set this to false if you only want one item selected at a time
        lastClickedRow: undefined, // keep track of the last clicked row
        tabIndex: -1, // set the tab index of the grid. 
        disableTextSelection: false, // disables text selection in the grid.
        enableColumnResize: true, // FUTURE - enable the ability to resize columns.
        enableSorting: true,
        beforeSelectionChange: function () { return true; }, // callback if you want to inspect something before selection, return false if you want to cancel the selection. return true otherwise.
        afterSelectionChange: function () {} // callback if you want to validate something after selection.
        rowTemplate: undefined, // Define a row Template to customize output
        headerRowTemplate: undefined // define a header row template for further customization.
        plugins: [] // array of plugin functions to register.
}
```
Most of the options are pretty self explanatory.