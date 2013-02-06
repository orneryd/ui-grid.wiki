ng-grid emits events up the scope to anyone who decides to listen to them:

When the grid data source is changed this event is fired letting you know that data was successfully modified.
```javascript
$scope.$emit('ngGridEventData', newData);
```

When the filter is changed this event is fired.
```javascript
$scope.$emit('ngGridEventFilter', newFilterText);
```

When new rows are rendered in the grid: (scrolling fires this a lot)
```javascript
$scope.$emit('ngGridEventRows', newRows);
```

When anyone groups the data 
```javascript
$scope.$emit('ngGridEventGroups', newGroups);
```

When sorting happens (see src/classes/column.js) this way you can detect wether or not the column is visible/ what direction it is sorted etc..
```javascript
$scope.$emit('ngGridEventSorted', SortedColumn);
```

When Columns are re-rderd you get an [] of all the columns in their current state.
```javascript
$scope.$emit('ngGridEventColumns', newColumns);
```