## Palette Functions

### palette($name, $default: null)
get color from scss-palette
* parameters
  * string $name : color name
  * color $default : fallback color
* return
  * color

### paletteMix($name1, $name2, $weight: 50%)
mix two palette colors
* parameters
  * string $name1
  * string $name2
  * number $weight: $name1 <- 0 ~ 100% -> $name2
* return
  * color

## Color Functions

### colorLightness($color)
custom lightness() function, see [color-contrast](https://www.w3.org/TR/AERT#color-contrast)
* parameter
  * color $color
* return
  * number 0~255

### getContrast($color, $dark: #000, $light: #FFF)
get contrast color
* parameters
  * color $color
  * color $dark : return this color if contrast color is dark.
  * color $light : return this color if contrast color is light.
* return
  * color $dark | $light