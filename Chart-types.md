Chart types define how data is presented on a chart.

## Overview

Vico offers three chart types:

- _Line charts_ display data as a continuous line.
- _Column charts_ display data in the form of columns. It is possible to display multiple columns per chart segment, in which case they can be grouped (displayed next to each other) or stacked (placed on top of one another).
- _Composed charts_ comprise two or more charts. The charts can be of the same type or of different types.

All chart types offer customization options, which are described later on in this wiki. You can create your own chart types by extending [`BaseChart`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart/-base-chart/?query=abstract%20class%20BaseChart%3Cin%20Model%20:%20ChartEntryModel%3E%20:%20Chart%3CModel%3E%20,%20BoundsAware) or [`Chart`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart/-chart/).

## Setting the type of a chart

You can set the type of a chart as follows:

- In the view system, use the `chart` attribute of [`ChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-chart-view/?query=class%20ChartView%C2%A0constructor(context:%20Context,%20attrs:%20AttributeSet?,%20defStyleAttr:%20Int)%20:%20BaseChartView%3CChartEntryModel%3E) (possible values: `line`, `column`, and `stackedColumn`). To create a composed chart, use [`ComposedChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-composed-chart-view/?query=class%20ComposedChartView%C2%A0constructor(context:%20Context,%20attrs:%20AttributeSet?,%20defStyleAttr:%20Int)%20:%20BaseChartView%3CComposedChartEntryModel%3CChartEntryModel%3E%3E) and its `charts` attribute (example: `line|column`). To provide a custom `Chart` implementation, use the `chart` field of [`BaseChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-base-chart-view/?query=abstract%20class%20BaseChartView%3CModel%20:%20ChartEntryModel%3E%20:%20View) (which is extended by `ChartView` and `ComposedChartView`).

- In Jetpack Compose, use the `chart` parameter of the [`Chart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart/-chart) composable. You can use the [`lineChart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart.line/line-chart) or [`columnChart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart.column/column-chart) function, or provide a custom `Chart` implementation. To create a composed chart, use the `+` operator:

    ```kt
    columnChart() + lineChart()
    ```

See [the sample app](https://github.com/patrykandpatryk/vico/tree/master/sample) for multiple examples in both Jetpack Compose and the view system.