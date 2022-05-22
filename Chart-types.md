Chart types define how data is presented on a chart.

## Overview

Vico offers three chart types:

- _Line charts_ display data as a continuous line. It is possible to display multiple lines in a single line chart.
    
    ![image](https://user-images.githubusercontent.com/56888459/164005646-269bedc2-8ea6-49ee-a894-bf3508d6a41b.png)

- _Column charts_ display data in the form of columns. It is possible to display multiple columns per chart segment, in which case they can be grouped (displayed next to each other) or stacked (placed on top of one another).  

    ![image](https://user-images.githubusercontent.com/56888459/164005290-db23ad39-206a-425a-b277-8a7281d5316a.png)

- _Composed charts_ comprise two or more charts. The charts can be of the same type or of different types. The charts in a composed chart can be independently scaled, which can be configured via the `targetVerticalAxisPosition` parameter of [`LineChart`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart.line/-line-chart/) and [`ColumnChart`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart.column/-column-chart/).

    ![Group 14](https://user-images.githubusercontent.com/56888459/164009105-e9fc68d5-94fd-4f68-b223-dee818a34a82.png)


All chart types offer customization options, which are described later on in this wiki. You can create your own chart types by extending [`BaseChart`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart/-base-chart/?query=abstract%20class%20BaseChart%3Cin%20Model%20:%20ChartEntryModel%3E%20:%20Chart%3CModel%3E%20,%20BoundsAware) or [`Chart`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart/-chart/).

## Setting the type of a chart

You can set the type of a chart as follows:

- In the view system, use the `chart` attribute of [`ChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-chart-view/?query=class%20ChartView%C2%A0constructor(context:%20Context,%20attrs:%20AttributeSet?,%20defStyleAttr:%20Int)%20:%20BaseChartView%3CChartEntryModel%3E) (possible values: `line`, `column`, and `stackedColumn`). To create a composed chart, use [`ComposedChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-composed-chart-view/?query=class%20ComposedChartView%C2%A0constructor(context:%20Context,%20attrs:%20AttributeSet?,%20defStyleAttr:%20Int)%20:%20BaseChartView%3CComposedChartEntryModel%3CChartEntryModel%3E%3E) and its `charts` attribute (example: `line|column`). To provide a custom `Chart` implementation, use the `chart` field of [`BaseChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-base-chart-view/?query=abstract%20class%20BaseChartView%3CModel%20:%20ChartEntryModel%3E%20:%20View) (which is extended by `ChartView` and `ComposedChartView`).

- In Jetpack Compose, use the `chart` parameter of the [`Chart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart/-chart) composable. You can use the [`lineChart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart.line/line-chart) or [`columnChart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart.column/column-chart) function, or provide a custom `Chart` implementation. To create a composed chart, use the `+` operator:

    ```kt
    columnChart() + lineChart()
    ```

## Examples

See [the sample app](https://github.com/patrykandpatryk/vico/tree/master/sample) for multiple examples in both Jetpack Compose and the view system.