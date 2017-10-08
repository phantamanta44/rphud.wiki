# Overview #
Expressions in RPHud are evaluated using a fairly powerful mathematical engine. An expression is essentially a mathematical expression that is simplified to a constant decimal number. Some examples of valid expressions are as follows:
```r
# Constant expression with the value of 42
answer_to_life = 42

# Constant expression with the value of one half
one_half = sin(pi / 6)

# Variable expression that represents double the player's XP level
double_xp_level = level * 2

# Variable expression that represents the fraction of the player's health remaining
hp_fraction = hp / hp_max

# Variable expression that represents the player's distance from the origin
dist = (x^2 + y^2 + z^2)^(1/2)
```
As can be seen, expressions have a lot of mathematical flexibility which can be harnessed with a good understanding of basic algebra.

# Provided Mathematical Constructs #
### Provided Operators ###

* Standard arithmetic (`+`, `-`, `*`, and `/`)
* Exponential (`^`)
* Modular division (`%`)
* Bitwise OR (`|`)
* Bitwise AND (`&`)
* Bitwise NOT (`~`)
* Bit shifts (`<<` and `>>`)

### Provided Functions ###

* `ceil(x)` - Rounds `x` up to the next integer.
* `floor(x)` - Rounds `x` down to the previous integer.
* `round(x)` - Rounds `x` to the nearest integer.
* `abs(x)` - Takes the absolute value of `x`.
* `sin(x)`, `cos(x)`, `tan(x)` - Standard trigonometric ratios
* `asin(x)`, `acos(x)`, `atan(x)` - Inverse trigonometric ratios
* `sinh(x)`, `cosh(x)`, `tanh(x)` - Hyperbolic trigonometric ratios
* `log(x)` - Takes the base-10 logarithm of `x`.
* `ln(x)` - Takes the base-e logarithm of `x`.
* `random()` - Gets a random number from 0 to 1.
* `rgb(r, g, b)` - Calculates a colour for the three given RGB values, from 0-255.
* `rgba(r, g, b, a)` - The same as the previous, but with an alpha component.
* `hsb(h, s, b)` - Calculates a colour for the three given HSB values; `h` is an angle from 0-360 and `s` and `b` are fractional values from 0 to 1.
* `lt(a, b)` - Checks if `a` is less than `b`.
* `lte(a, b)` - Checks if `a` is less than or equal to `b`.
* `gt(a, b)` - Checks if `a` is greater than `b`.
* `gte(a, b)` - Checks if `a` is greater than or equal to `b`.
* `eq(a, b)` - Checks if `a` is equal to `b`.
* `ne(a, b)` - Checks if `a` is not equal to `b`.
* `xor(a, b)` - Calculates bitwise XOR (`a ^ b`).
* `deg2rad(x)` - Converts `x` from degrees to radians.
* `rad2deg(x)` - Converts `x` from radians to degrees.
* `itemcount(id, meta)` - Counts the number of an item present in the player's inventory.
* `potactive(id)` - Checks if the player has a potion effect active.
* `pottime(id)` - Gets the remaining ticks of a potion effect, or -1 if the player doesn't have the effect.
* `potlevel(id)` - Gets the potion level of a potion effect, or -1 if the player doesn't have the effect.

It's important to note that trigonometric functions operate on radians rather than degrees. Functions that return a boolean (true or false) value return either a one or a zero if the statement if true or false, respectively.

### Provided Variables ###

* `pi` - Mathematical constant Pi
* `e` - Mathematical constant e
* `systime` - The current system time, in milliseconds since January 1, 1970.
* `time` - The current ingame time.
* `daytime` - The current time of day ingame, from 0 to 24000.
* `vp_width` - The width of the Minecraft window.
* `vp_height` - The height of the Minecraft window.
* `hp` - The player's current HP.
* `hp_max` - The player's current max HP. Affected by things such as health boost potions.
* `xp` - The filled fraction of the player's XP bar.
* `level` - The player's XP level.
* `score` - The player's score, whatever that may mean.
* `x`, `y`, `z` - The player's current coordinates.
* `vel_x`, `vel_y`, `vel_z` - The player's current speed along each axis.
* `sneaking`, `sprinting` - The player's current control state. Take on values of `1` and `0` for "on" and "off", respectively.
* `pitch` - The player's angle of depression/elevation from the horizontal, in degrees.
* `yaw` - The player's yaw. It's recommended you use `angle` for calculations instead.
* `angle` - The player's facing direction, increasing counterclockwise from zero at east. Expressed in degrees.
* `food` - The player's current food level.
* `food_max` - The player's maximum food level.
* `sat` - The player's saturation.
* `held_item` - The currently held item's ID, or 0 if none exists.
* `held_meta` - The currently held item's meta, or 0 if none exists.
* `held_count` - The currently held itemstack's size.