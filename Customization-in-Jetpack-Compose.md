This document outlines how to customize charts via Jetpack Compose.

## `ProvideChartStyle`

The easiest way to customize the appearance of charts in Jetpack Compose is to provide a custom `ChartStyle`
implementation via `ProvideChartStyle`. This enables you to customize the colors, dimensions,
typography, and more. All charts and their components use the style provided by `ProvideChartStyle`
by default, but you can customize each chart individually if needed. For example, the `lineChart`
function allows you to specify the line thickness, the line color, and so on. The default values
for these parameters are `currentChartStyle.lineChart.lineThickness` and
`currentChartStyle.lineChart.lineColor`. `ProvideChartStyle` is similar to `MaterialTheme` from
`compose.material` and `compose.material3`. It can be used as follows:

```kt
ProvideChartStyle(chartStyle = ChartStyle(...)) {
   ...
}
```

## `m2ChartStyle` & `m3ChartStyle`

If you use `compose.material` or `compose.material3` in your app, you can use the `m2ChartStyle`
(`compose-m2` artifact) or `m3ChartStyle` (`compose-m3` artifact) function to create a baseline `ChartStyle`
implementation that uses the colors from your app’s Material Theme:

```kt
ProvideChartStyle(chartStyle = m3ChartStyle()) {
    ...
}
```

## `ChartStyle`

A `ChartStyle` instance comprises these fields:

| Field | Description | Notes |
| --- | --- | --- |
| `axis` | The appearance of chart axes (a `ChartStyle.Axis` instance). | See [the `ChartStyle.Axis` documentation](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.style/-chart-style/-axis/) for details on its fields. |
| `columnChart` | The appearance of column charts (a `ChartStyle.ColumnChart` instance). | See [the `ChartStyle.ColumnChart` documentation](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.style/-chart-style/-column-chart/) for details on its fields. |
| `lineChart` | The appearance of line charts (a `ChartStyle.LineChart` instance). | See [the `ChartStyle.LineChart` documentation](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.style/-chart-style/-line-chart/) for details on its fields. |
| `marker` | The appearance of chart markers (a `ChartStyle.Marker` instance). | See [the `ChartStyle.Marker` documentation](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.style/-chart-style/-marker/) for details on its fields. |
| `elevationOverlayColor` | The color used for elevation overlays. | |