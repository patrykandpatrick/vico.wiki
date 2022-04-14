In addition to customizing charts, you can add decorations and markers to them.

## Decorations

Decorations display an additional layer of data. They can be added to a chart as follows:

- In Jetpack Compose, use the `decorations` parameter of [`columnChart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart.column/column-chart) and [`lineChart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.chart.line/line-chart).
- In the view system, use the `addDecoration`, `addDecorations`, `setDecorations`, `removeDecoration`, and `removeDecorations` functions. These are accessible via the `chart` field of [`BaseChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-base-chart-view/) (which is extended by [`ChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-chart-view/) and [`ComposedChartView`](https://vico.patrykandpatryk.com/vico/view/com.patrykandpatryk.vico.view.chart/-composed-chart-view/)).

### Threshold lines

Threshold lines are horizontal lines or boxes that highlight a specific value or range of values. You can use them to mark averages, target values, and so on. To create a threshold line, use the [`ThresholdLine`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart.decoration/-threshold-line/) class. It has two constructors: one for a threshold line highlighting a single value, and another one for a threshold line highlighting a range of values.

Some examples:

- a threshold line highlighting a range

    ```kotlin
    ThresholdLine(
        thresholdRange = 2f..3f,
        lineComponent = ShapeComponent(
            color = Color.BLACK,
            dynamicShader = ComponentShader(
                ShapeComponent(shape = Shapes.pillShape, color = Color.DKGRAY),
                componentSizeDp = 4f,
            ),
            strokeWidthDp = 2f,
        ),
        labelComponent = textComponent(Color.Black).setPadding(horizontal = 8f),
    )
    ```

    ![](https://user-images.githubusercontent.com/14221573/162613553-8e2bb8ae-dbe5-4d99-bebc-cf6cd0c66fe4.png)

- a threshold line highlighting a single value

    ```kotlin
    ThresholdLine(
        thresholdValue = 2.5f,
        lineComponent = ShapeComponent(
            color = Color.BLACK,
            shape = Shapes.roundedCornerShape(bottomLeftPercent = 100)
        ),
        labelComponent = buildTextComponent {
        color = Color.WHITE
        background = ShapeComponent(
            shape = CorneredShape(
                topLeft = Corner.Relative(
                    percentage = 25,
                    cornerTreatment = RoundedCornerTreatment,
                ),
                topRight = Corner.Relative(
                    percentage = 50,
                    cornerTreatment = CutCornerTreatment,
                ),
            ),
            color = Color.BLACK,
        }.setPadding(horizontal = 8f),
        minimumLineThicknessDp = 2f,
    )
    ```

    ![](https://user-images.githubusercontent.com/14221573/163044479-6a45dc83-382d-4b8f-922a-25e2a9cb4a86.png)

## Markers

Markers highlight the _y_ value corresponding to a specific value on the x-axis. They can be shown when a chart is touched, or you can make them persistent. To create a marker, use the [`MarkerComponent`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.marker/-marker-component/) class or create your own implementation of the `Marker` interface. A marker can be added to a chart as follows:

- In Jetpack Compose, use the `marker` parameter of the `Chart` composable to add a marker displayed when a chart is touched, and use the `persistentMarkers` parameter of `columnChart` and `lineChart` to add persistent markers.
- In the view system, use use the `marker` field of `BaseChartView` to add a marker displayed when a chart is touched, and use the `addPersistentMarker`, `setPersistentMarkers`, and `removePersistentMarker` functions to add and remove persistent markers. These functions are accessible via the `chart` field of `BaseChartView` (which is extended by `ChartView` and `ComposedChartView`).

Below is an example of how a marker can be created. Also see [`getMarker` in the sample app](https://github.com/patrykandpatryk/vico/blob/master/sample/src/main/java/com/patrykandpatryk/vico/sample/component/Marker.kt#L38).

```kotlin
val labelBackgroundShape = MarkerCorneredShape(all = Corner.FullyRounded)

val label = buildTextComponent {
    color = Color.WHITE
    padding = dimensionsOf(horizontalDp = 8f, verticalDp = 4f)
    typeface = Typeface.MONOSPACE
    background = ShapeComponent(shape = labelBackgroundShape)
        .setShadow(
            color = Color.BLACK.copyColor(alpha = 0.3f),
            radius = SHADOW_RADIUS,
            dy = SHADOW_DY,
            applyElevationOverlay = true,
        )
}

val indicator = OverlayingComponent(
    outer = ShapeComponent(shape = pillShape, color = Color.BLACK.copyColor(alpha = 0.25f)),
    innerPaddingAllDp = 10f,
    inner = OverlayingComponent(
        outer = ShapeComponent(shape = pillShape),
        inner = ShapeComponent(shape = pillShape, color = Color.GRAY),
        innerPaddingAllDp = 5f,
    ),
)

val guideline = LineComponent(
    color = guidelineColor,
    thicknessDp = 2f,
    shape = DashedShape(shape = pillShape, dashLengthDp = 8f, gapLengthDp = 4f)
)

return object : MarkerComponent(
    label = label,
    indicator = indicator,
    guideline = guideline,
) {
    init {
        indicatorSizeDp = INDICATOR_SIZE_DP
    }

    override fun getInsets(context: MeasureContext, outInsets: Insets) = with(context) {
        outInsets.top = label.getHeight(context) + labelBackgroundShape.tickSizeDp.pixels +
            SHADOW_RADIUS.pixels * SHADOW_RADIUS_TO_PX_MULTIPLIER - SHADOW_DY.pixels
    }
}
```

![](https://user-images.githubusercontent.com/14221573/163259179-4d95a9d5-3ec7-4e0d-aff7-64b5bd940a07.png)
