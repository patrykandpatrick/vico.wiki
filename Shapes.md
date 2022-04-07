# Shapes
[Shapes](../../vico/blob/master/vico/core/src/main/java/com/patrykandpatryk/vico/core/component/shape/Shape.kt) define an appearance of [ShapeComponent](../../vico/blob/master/vico/core/src/main/java/com/patrykandpatryk/vico/core/component/shape/ShapeComponent.kt).

Most of predefined `Shape` implementations are accessible with `Shapes` object.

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