# Overview #
Properties of components each have their unique types. These types are each interpreted differently by RPHud, so it's essential to know how to express your properties in the proper format.

# Type List #
### Integer ###
An expression representing an integral number. If the result is not an integer, it is rounded to the nearest integer.
```r
# Property takes on a value of 5
integer_property = 5

# Property takes on a value of 7
integer_property = 6.72

# Property takes on a value of 95, for example
integer_property = 100 * hp / hp_max
```

### Decimal ###
An expression representing a decimal number.
```r
# Property takes on a value of 3.1415
decimal_property = 3.1415

# Property takes on a value of 0.1111...
decimal_property = 1 / 9

# Property takes on a value of 95.274, for example
decimal_property = 100 * hp / hp_max
```

### Boolean ###
A value of either true or false.
```r
# Property takes on a value of true
bool_property = true

# Property takes on a value of true
bool_property = yes

# Property takes on a value of false
bool_property = false

# Property takes on a value of false
bool_property = disabled
```

### Text ###
A sequence of letters. Supports interpolation of expressions through the syntax `${expression}`.
```r
# Property takes on a value of "Hello, world!"
text_property = Hello, world!

# Property takes on a value of "Four cubed minus one is equal to 63"
text_property = Four cubed minus one is equal to ${4^3 - 1}

# Property takes on a value of "HP: 95%", for example
text_property = HP: ${100 * hp / hp_max}%
```
It's important to note that all expressions are rounded to the nearest integer before being interpolated.

### Alignment ###
An alignment with a section of the screen. Usually used to tell RPHud where a component should be placed.
```r
alignment_property = top-right
alignment_property = bottom
alignment_property = center
```

### Orientation ###
A direction for an object to flow. For example, used to tell RPHud which direction an icon bar should go.
```r
orientation_property = up
orientation_property = left
orientation_property = down
orientation_property = right
```

### Resource ###
A resource to be loaded. For example, tells RPHud which image should be used in an image component. Consists of a resource domain and a resource path, in the format `domain:path`. The domain tells RPHud which subfolder of `assets/` the path is rooted in, and the path indicates which file under that domain is the actual resource.
```r
# The vanilla icons.png file
resource_property = minecraft:textures/gui/icons.png

# The file assets/rphud/some/random/folders/test.png
resource_property = rphud:some/random/folders/test.png

# The file assets/gigga/swagmoneymillionaire.png
resource_property = gigga:swagmoneymillionaire.png
```