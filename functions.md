## Palette Functions

### palette
get color from scss-palette
* Syntax
```scss
$color: palette($name, $default: null);
```
* Parameters
  * $name: string, color name
  * $default: color, fallback color
* Return
  * color

### paletteMix
mix two palette colors
* Syntax
```scss
$color: paletteMix($name1, $name2, $weight: 50%);
```
* Parameters
  * $name1: string
  * $name2: string
  * $weight: number, $name1 <- 0 ~ 100% -> $name2
* Return
  * color

## Color Functions

### colorLightness
custom lightness() function, see [color-contrast](https://www.w3.org/TR/AERT#color-contrast)
* Syntax
```scss
$number: colorLightness($color);
```
* Parameter
  * $color: color
* Return
  * number, 0~255

### getContrast
get contrast color
* Syntax
```scss
$color: getContrast($color, $dark: #000, $light: #fff);
```
* Parameters
  * $color: color 
  * $dark: color, return this color if contrast color is dark.
  * $light: color, return this color if contrast color is light.
* Return
  * color, $dark|$light