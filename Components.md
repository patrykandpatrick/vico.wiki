`Component` is a basic building block of nearly every part of Vico. It is used to draw content (e.g. a shape) in a given rectangle.

## `ShapeComponent`
A subclass of `Component` that draws a [`Shape`](../wiki/Shapes). The `Shape` can have a specific solid color, a stroke, or [`DynamicShader`](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.shape.shader/-dynamic-shader/?query=fun%20interface%20DynamicShader). For all available parameters, [see the documentation](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.shape/-shape-component/-shape-component).

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162613553-8e2bb8ae-dbe5-4d99-bebc-cf6cd0c66fe4.png">
</p>
<p align = "center">
<code>ShapeComponent</code> used in <a href="https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.chart.decoration/-threshold-line/"><code>ThresholdLine</code></a>.
</p>

The following `ShapeComponent` can be created as follows.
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