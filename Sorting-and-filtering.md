__Builtin sorting__
***
We tried to make koGrid do as good a job as sorting your data as possible by inspecting the data and attempting to "guess" what kind of data you have. All you have to do is click the header to sort! If you want to disable the feature you have two options:

1. Turn off sorting on the entire grid:
```javascript
    $scope.gridOptions = { data : myData,
                           enableSorting: false};
```
2. Turn off sorting on a column by column basis (see [Defining Columns](https://github.com/Crash8308/ng-grid/wiki/Defining-Columns))

If you have a custom sorting algorithm you can specify that in a column definition as well.(see [Defining Columns](https://github.com/Crash8308/ng-grid/wiki/Defining-Columns))
