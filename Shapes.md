[Shapes](../../vico/blob/master/vico/core/src/main/java/com/patrykandpatryk/vico/core/component/shape/Shape.kt) define an appearance of [ShapeComponent](../../vico/blob/master/vico/core/src/main/java/com/patrykandpatryk/vico/core/component/shape/ShapeComponent.kt).

Most of predefined `Shape` implementations are accessible via the `Shapes` object.

## Rectangle Shape
The simplest type of the `Shape`, which displays a rectangle with sharp edges.

```kotlin
Shapes.rectShape
```

![Rectangle Shape](https://github.com/patrykandpatryk/vico/blob/0e00c1251388fa85f8cc597021cfedaf886b37e4/images/shapes/rect.png)

## Pill Shape
Displays a rectangle with all of its edges fully rounded.

```kotlin
Shapes.pillShape
```

![Pill Shape](https://github.com/patrykandpatryk/vico/blob/0e00c1251388fa85f8cc597021cfedaf886b37e4/images/shapes/pill.png)

## Rounded Corner Shape
Displays a rectangle with its edges rounded by specified radius values.

```kotlin
Shapes.roundedCornerShape(allPercent = 25)
```

![Rounded Corner Shape with 25% corner radius](https://github.com/patrykandpatryk/vico/blob/cd7c60f783a5469e783b5c8379cbe026cc83b987/images/shapes/rounded_corner_shape_25.png)
---
```kotlin
Shapes.roundedCornerShape(topLeftPercent = 50, bottomRightPercent = 75)
```

![Rounded Corner Shape with custom corner radius](https://user-images.githubusercontent.com/14221573/162266724-ef05bb8c-dff3-44be-87b3-cfcfe3cb5538.png)

## Cut Corner Shape

Displays a rectangle with its edges cut by specified radius values.

```kotlin
Shapes.cutCornerShape(allPercent = 25)
```

![Cut Corner Shape with 25% corner radius](https://github.com/patrykandpatryk/vico/blob/78b59ffe029fd01887183bfe494f1367e6c0cb56/images/shapes/cut_corner_shape_25.png)
---
```kotlin
Shapes.cutCornerShape(topRightPercent = 100, bottomLeftPercent = 15)
```

![CutCorner Shape with custom corner radius](https://github.com/patrykandpatryk/vico/blob/78b59ffe029fd01887183bfe494f1367e6c0cb56/images/shapes/cut_corner_shape_custom_1.png)

## Drawable Shape

`Drawable`s can be converted to `Shape`s.  
The built-in converting function can:
1. Keep the `Drawable`’s aspect ratio to prevent it from being stretched.
1. Apply a tint equal to a parent `ShapeComponent`’s color.
1. User another `Shape` to fill a remaining space if `Drawable` can’t fill all of the available space.

```kotlin
Shapes.drawableShape(
    drawable = getDrawable(id = R.drawable.ic_baseline_android_24),
    keepAspectRatio = true,
    otherShape = Shapes.pillShape,
)
```
![Horizontal drawable shape](https://github.com/patrykandpatryk/vico/blob/bc096d0a6266757a2b74fe990e632d22dc7609d2/images/shapes/drawable_shape_horizontal.png)
![Vertical drawable shape](https://github.com/patrykandpatryk/vico/blob/bc096d0a6266757a2b74fe990e632d22dc7609d2/images/shapes/drawable_shape_vertical.png)
---
```kotlin
Shapes.drawableShape(getDrawable(id = R.drawable.ic_baseline_android_24))
```
![Stretched drawable shape](https://github.com/patrykandpatryk/vico/blob/bc096d0a6266757a2b74fe990e632d22dc7609d2/images/shapes/drawable_shape_stretched.png)

