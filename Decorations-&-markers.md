In addition to customizing charts, you can add decorations and markers to them.

## Decorations

Decorations are drawn on top of charts and display an additional layer of data. They can be added to a chart as follows:

- In Jetpack Compose, use the `decorations` parameter of `columnChart` and `lineChart`.
- In the view system, use the `addDecoration`, `addDecorations`, `setDecorations`, `removeDecoration`, and `removeDecorations` functions. These are accessible via the `chart` field of `BaseChartView` (which is extended by `ChartView` and `ComposedChartView`).

### Threshold lines

Threshold lines are horizontal lines or boxes that highlight a specific value or range of values. You can use them to mark averages, target values, and so on. To create a threshold line, use the `ThresholdLine` class. It has two constructors: one for a threshold line highlighting a single value, and another one for a threshold line highlighting a range of values.

## Markers

Markers highlight the _y_ value corresponding to a specific value on the x-axis. They can be shown when a chart is touched, or you can make them persistent. To create a marker, use the `MarkerComponent` class or create your own implementation of the `Marker` interface. A marker can be added to a chart as follows:

- In Jetpack Compose, use the `marker` parameter of the `Chart` composable to add a marker displayed when a chart is touched, and use the `persistentMarkers` parameter of `columnChart` and `lineChart` to add persistent markers.
- In the view system, use use the `marker` field of `BaseChartView` to add a marker displayed when a chart is touched, and use the `addPersistentMarker`, `setPersistentMarkers`, and `removePersistentMarker` functions to add and remove persistent markers. These functions are accessible via the `chart` field of `BaseChartView` (which is extended by `ChartView` and `ComposedChartView`).

See [`getMarker` in the sample app](https://github.com/patrykandpatryk/vico/blob/master/sample/src/main/java/com/patrykandpatryk/vico/sample/component/Marker.kt#L38) for an example of how markers can be created.