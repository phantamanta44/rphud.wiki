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
An alignment with a section of the screen.
```
alignment_property = top-right
alignment_property = bottom
alignment_property = center
```