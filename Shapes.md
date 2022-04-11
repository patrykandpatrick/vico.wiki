[Shapes](../../vico/blob/master/vico/core/src/main/java/com/patrykandpatryk/vico/core/component/shape/Shape.kt) define an appearance of [ShapeComponent](../../vico/blob/master/vico/core/src/main/java/com/patrykandpatryk/vico/core/component/shape/ShapeComponent.kt).

Most of predefined `Shape` implementations are accessible via the `Shapes` object.

## Rectangle Shape
The simplest type of the `Shape`, which displays a rectangle with sharp edges.

```kotlin
Shapes.rectShape
```
<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162823968-18f1f50a-6009-49f6-add9-8932eb46f771.png">
</p>

## Pill Shape
Displays a rectangle with all of its edges fully rounded.

```kotlin
Shapes.pillShape
```

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162823908-9ef23821-2c66-41f0-94e5-0edf9d50662e.png">
</p>

## Rounded Corner Shape
Displays a rectangle with its edges rounded by specified radius values.

```kotlin
Shapes.roundedCornerShape(allPercent = 25)
```
<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162823775-53b2fcd4-0d5c-4f33-b1d4-f191a2525e2a.png">
</p>

---

```kotlin
Shapes.roundedCornerShape(topLeftPercent = 50, bottomRightPercent = 75)
```

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162823700-3b620e8f-8f76-472b-a82c-48f071088426.png">
</p>

## Cut Corner Shape

Displays a rectangle with its edges cut by specified radius values.

```kotlin
Shapes.cutCornerShape(allPercent = 25)
```

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162823322-efe6ef56-4539-4337-86fb-9d18f44885d1.png">
</p>

----
```kotlin
Shapes.cutCornerShape(topRightPercent = 100, bottomLeftPercent = 15)
```

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162823216-b59a0e39-c78d-4cda-9362-8803cd830fa4.png">
</p>

## Drawable Shape

`Drawable`s can be converted to `Shape`s.  
The built-in converting function can:
1. Keep the `Drawable`’s aspect ratio to prevent it from being stretched.
1. Apply a tint equal to a parent `ShapeComponent`’s color.
1. Use another `Shape` to fill a remaining space if `Drawable` can’t fill all of the available space.

```kotlin
Shapes.drawableShape(
    drawable = getDrawable(id = R.drawable.ic_baseline_android_24),
    keepAspectRatio = true,
    otherShape = Shapes.pillShape,
)
```
<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162821561-3073557a-218c-4790-9650-0018066b38c0.png">
<img src = "https://user-images.githubusercontent.com/14221573/162821852-0e87c818-04a3-42b2-9400-510e6ef35bea.png">
</p>

---
```kotlin
Shapes.drawableShape(getDrawable(id = R.drawable.ic_baseline_android_24))
```
<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162820545-b7fee066-74eb-4b32-b122-b4a0c18f33e1.png">
</p>

## `DashedShape`

`DashedShape` draws a dashed line along a path by interchangeably drawing a provided shape and leaving a gap. It is used for the default axis guidelines, among other things. For all available parameters, [see the documentation](https://vico.patrykandpatryk.com/vico/core/com.patrykandpatryk.vico.core.component.shape/-dashed-shape/?query=class%20DashedShape(shape:%20Shape,%20dashLengthDp:%20Float,%20gapLengthDp:%20Float,%20fitStrategy:%20DashedShape.FitStrategy)%20:%20Shape).

```kotlin
Shapes.dashedShape(
    shape = Shapes.cutCornerShape(topRightPercent = 50, bottomLeftPercent = 50),
    dashLength = 24.dp,
    gapLength = 8.dp,
)
```

<p align = "center">
<img src = "https://user-images.githubusercontent.com/14221573/162818620-a44602af-bfa2-4c7e-b536-b447d62b14f8.png">
</p>
<p align = "center">
<code>DashedShape</code> using <code>CutCornerShape</code> as dashes.
</p>
