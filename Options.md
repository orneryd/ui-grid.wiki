```javascript
defaults = {
    //Default sizes:
    rowHeight: 30, // Height of rows
    columnWidth: 100, // default column width - may get removed
    headerRowHeight: 30,
    footerRowHeight: 55,
    filterRowHeight: 30,
    pageSize: 250, //Paging: Size of Paging data
    totalServerItems: undefined, //Paging: how many items are on the server
    currentPage: 1, //Paging: initial displayed page.
    selectedIndex: 0, //index of the selectedItem in the data array
    tabIndex: -1,

    //Default templates: See below for Template's page - Getting revamped
    rowTemplate: 'ngRowTemplate',
    headerTemplate: 'ngHeaderRowTemplate',
    headerCellTemplate: 'ngHeaderCellTemplate',
    footerTemplate: 'ngFooterTemplate',

    // Flags
    footerVisible: true,
    canSelectRows: true,
    autogenerateColumns: true,
    enablePaging: false,
    displaySelectionCheckbox: true, //toggles whether row selection check boxes appear
    useExternalFiltering: false,
    useExternalSorting: false,
    disableTextSelection: false,
    enableColumnResize: true,
    includeDestroyed: false, // flag to show _destroy=true items in grid
    selectWithCheckboxOnly: false,
    keepLastSelectedAround: false,
    isMultiSelect: true,
    displayRowIndex: true, //shows the rowIndex cell at the far left of each row

    // meaty stuff
    data: [],
    columnDefs: [],
    selectedItems: [], 
    pageSizes: [250, 500, 1000], //page Sizes
    filterInfo: undefined, // holds filter information (fields, and filtering strings)
    sortInfo: undefined, // similar to filterInfo
    lastClickedRow: undefined,
    filterWildcard: "*"
}
```
Most of the options are pretty self explanatory.