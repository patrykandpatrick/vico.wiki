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

| Name | Description | Type |
| --- | --- | --- |
| `axisLineStyle` | The style of the axis line. | A [`LineComponentStyle`](#linecomponentstyle) attribute set. |
| `axisGuidelineStyle` | The style of axis guidelines. | A [`LineComponentStyle`](#linecomponentstyle) attribute set. |
| `axisTickStyle` | The style of axis ticks. | A [`LineComponentStyle`](#linecomponentstyle) attribute set. |
| `axisLabelStyle` | The style of axis labels. | A [`LabelStyle`](#labelstyle) attribute set. |
| `axisTickLength` | The length of axis ticks. | A dimension. |
| `axisLabelBackground` | The background for axis labels. | A color or a [`Shape`](#shape) attribute set. |
| `verticalAxisHorizontalLabelPosition` | The horizontal position of the labels on this axis if it is vertical. | `outside` or `inside`. |
| `verticalAxisVerticalLabelPosition` | The vertical position of the labels on this axis is if it vertical. | `top`, `center`, or `bottom`. |

### `ComponentStyle`

### `ColumnChartStyle`

### `LabelStyle`

### `LineChartStyle`

| Name | Description | Type |
| --- | --- | --- |
| `color` | The line color. | A color. |
| `gradientTopColor` | The top color of the vertical background gradient. | A color. |
| `gradientBottomColor` | The bottom color of the vertical background gradient. | A color. |
| `pointSize` | The point size. | A dimension. |
| `spacing` | The point spacing. | A dimension. |
| `lineThickness` | The thickness of the line. | A dimension. |
| `pointStyle` | The style of points. | A [`ComponentStyle`](#componentstyle) attribute set. |
| `cubicStrength` | The strength of the cubic bezier curve between each key point on the line. | A fraction. |

### `LineComponentStyle`

### `Shape`