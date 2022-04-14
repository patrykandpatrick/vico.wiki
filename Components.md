`Component` is the basic building block for nearly every part of Vico. It is used to draw content (e.g., a shape) in a given rectangle.

## `ShapeComponent`

`ShapeComponent` is a subclass of `Component` that draws a [`Shape`](../wiki/Shapes). The `Shape` can have a specific solid color, a stroke, or a [`DynamicShader`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.shape.shader/-dynamic-shader/?query=fun%20interface%20DynamicShader). For all available parameters, [see the documentation](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.shape/-shape-component/-shape-component).

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162613553-8e2bb8ae-dbe5-4d99-bebc-cf6cd0c66fe4.png">
</p>
<p align = "center">
A <code>ShapeComponent</code> used in a <a href="https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart.decoration/-threshold-line/"><code>ThresholdLine</code></a>.
</p>

The above `ShapeComponent` can be created as follows.

```kotlin
ShapeComponent(
    color = Color.BLACK,
    dynamicShader = ComponentShader(
        ShapeComponent(shape = Shapes.pillShape, color = Color.DKGRAY),
        componentSizeDp = 4f,
    ),
    strokeWidthDp = 2f,
    strokeColor = Color.BLACK,
)
```

## `LineComponent`
`LineComponent` is an extension of `ShapeComponent` that allows for specifying a fixed thickness of the drawn line.
It is used, for example, to draw columns in [`ColumnChart`](https://vico.patrykandpatryk.com/vico/compose/com.patrykandpatryk.vico.compose.style/-chart-style/-column-chart/), and axis lines, ticks, and guidelines in [`Axis`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.axis/-axis/).

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162616268-1d7e399f-654e-44f3-b07c-c11e6b733a1c.png">
</p>
<p align = "center">
A <code>LineComponent</code> used in a <code>ColumnChart</code>.
</p>

The above `LineComponent` can be created as follows.

```kotlin
LineComponent(
    color = Color.BLACK,
    thicknessDp = 8f,
    shape = Shapes.roundedCornerShape(
        allPercent = 40,
    ),
)
```

## `TextComponent`

`TextComponent` renders text on Android’s `Canvas`. It is used for elements such as axis labels. `TextComponent` supports automatic
line breaks, rotation, backgrounds, margins, padding, and more. For all available parameters, [see the documentation](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.text/-text-component/?query=open%20class%20TextComponent%20:%20Padding,%20Margins).

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162622051-be742fe1-1e50-4af7-a36c-5898a6ff8367.png">
</p>
<p align = "center">
A <code>TextComponent</code> used in the start and bottom axes of a chart.
</p>

The above `TextComponent` can be created as follows:

```kotlin
buildTextComponent {
    color = Color.BLACK
    textSizeSp = 12f
    typeface = Typeface.MONOSPACE
    ellipsize = TextUtils.TruncateAt.END
}
```

The `buildTextComponent` DSL is the quickest way to create a `TextComponent`, but you can also use [the `Builder` class](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.text/-text-component/-builder/?query=class%20Builder).

## `OverlayingComponent`

`OverlayingComponent` overlays one component with another one and allows for specifying the padding between the two components. This enables the creation of complex UI elements. For all parameters of `OverlayingComponent`, [see the documentation](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component/-overlaying-component/?query=class%20OverlayingComponent(outer:%20Component,%20inner:%20Component,%20innerPaddingStartDp:%20Float,%20innerPaddingTopDp:%20Float,%20innerPaddingEndDp:%20Float,%20innerPaddingBottomDp:%20Float)%20:%20Component).

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162825629-89810adc-1848-444a-b97a-f5a035d5d2d7.png">
</p>
<p align = "center">
An <code>OverlayingComponent</code> used in a chart marker.
</p>

The above `OverlayingComponent` can be created as follows:
```kotlin
OverlayingComponent(
    outer = ShapeComponent(shape = pillShape, color = Color.BLACK.copyColor(alpha = 0.25f)),
    innerPaddingAllDp = 10f,
    inner = OverlayingComponent(
        outer = ShapeComponent(shape = pillShape, color = Color.BLACK),
        inner = ShapeComponent(shape = pillShape, color = Color.GRAY),
        innerPaddingAllDp = 5f,
    ),
)
```
