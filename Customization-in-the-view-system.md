In the view system, charts can be customized via XML attributes. You can make more advanced changes programmatically.

## View attributes

### `BaseChartView` attributes

| Name | Description | Type |
| --- | --- | --- |
| `axisStyle` | The style of chart axes. | An [`Axis`](#axis) attribute set. |
| `columnChartStyle` | The style of column charts. | A [`ColumnChartStyle`](#columnchartstyle) attribute set. |
| `lineChartStyle` | The style of line charts. | A [`LineChartStyle`](#linechartstyle) attribute set. |
| `show*Axis` | Whether to show a specific axis. | A boolean. |
| `chartHorizontalScrollingEnabled` | Whether to enable horizontal scrolling. | A boolean. |
| `chartZoomEnabled` | Whether to enable zooming. | A boolean. |

### `ChartView` attributes

`ChartView` has all the attributes of `BaseChartView`, plus the following.

| Name | Description | Value |
| --- | --- | --- |
| `chart` | The chart type. | `column`, `stackedColumn`, or `line`. |

### `ComposedChartView` attributes

`ComposedChartView` has all the attributes of `BaseChartView`, plus the following.

| Name | Description | Value |
| --- | --- | --- |
| `charts` | The chart types. | Any combination of `column`, `stackedColumn`, and `line` (e.g., `column\|line`). |

## Attribute sets

### `Axis`

### `ComponentStyle`

### `ColumnChartStyle`

### `LabelStyle`

### `LineChartStyle`

### `LineComponentStyle`

### `Shape`