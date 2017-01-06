# Overview #
Components are new, non-vanilla HUD elements that can be added through RPHud. Each component has different properties that can be defined to make the components look and behave in certain ways.

# Component List #
### `rect` ###
A basic component that draws a coloured rectangle on the HUD.
```r
# Draws a rectangle at (4, 4) that changes width based on player health (i.e. a health bar)
rect
    x      = 4
    y      = 4
    width  = 128 * hp / hp_max
    height = 10
    colour = rgb(0, 255, 0)
end
```
Properties:
* `align`, of type `alignment` - The origin of the rectangle's position. Defaults to `top-left` if not provided.
* `x`, `y`, of type `integer` - The rectangle's offset from its origin (i.e. its position).
* `width`, `height`, of type `integer` - The rectangle's dimensions.
* `colour`, of type `integer` - The rectangle's colour.

### `text` ###
A basic component that draws text on the HUD.
```r
# Draws a text at (4, 4) that cycles colours
text
    x      = 4
    y      = 4
    text   = Cool Resource Pack v2.1
    colour = hsb((systime / 3000) % 360, 1, 1)
end
```
Properties:
* `align`, of type `alignment` - The origin of the text's position. Defaults to `top-left` if not provided.
* `x`, `y`, of type `integer` - The offset of the text from the origin (i.e. its position).
* `text`, of type `text` - The text to display.
* `colour`, of type `integer` - The colour of the text.
* `shadow`, of type `boolean` - Whether to draw a shadow underneath the text or not. Defaults to `true` if not provided.

### `img` ###
A component that displays an image on the HUD.
```r
# Draws a sort of blood splatter effect when the player is at low health
img
    x        = 0
    y        = 0
    width    = vp_width
    height   = vp_height
    source   = rphud:blood.png
    opacity  = 1 - hp_percent
end
```
Properties:
* `align`, of type `alignment` - The origin of the image's position. Defaults to `top-left` if not provided.
* `x`, `y`, of type `integer` - The image's offset from its origin (i.e. its position).
* `width`, `height`, of type `integer` - The rendered size of the image on the HUD.
* `u`, `v`, of type `integer` - The top-left coordinate of the section of the image to render. Defaults to (0, 0) if not provided.
* `sectionwidth`, `sectionheight`, of type `integer` - The width and height of the section of the image to render. Defaults to the `width` and `height` properties if not provided.
* `opacity`, of type `decimal` - The opacity of the image to render, from 0 to 1. Defaults to 1 if not provided.
* `source`, of type `resource` - The image to render.
* `texturewidth`, `textureheight`, of type `integer` - The width and height of the image. Defaults to the properties `width` and `height` if not provided.

### `iconbar` ###
A complex component that displays a bar of icons similar to the vanilla health and food bars.
```r
# I accidentally deleted my example for this one -- I'll make another one later
```
Properties:
* `align`, of type `alignment` - The origin of the iconbar's position. Defaults to `top-left` if not provided.
* `dir`, of type `orientation` - The direction the bar should flow in. Defaults to `right` if not provided.
* `x`, `y`, of type `integer` - The bar's offset from its origin (i.e. its position).
* `width`, `height` of type `integer` - The dimensions of one of the bar's icons.
* `opacity`, of type `decimal` - The opacity of the bar, from 0 to 1. Defaults to 1 if not provided.
* `fullu`, `fullv`, of type `integer` - The top-left coordinate of the section of the image for the full icon.
* `fullsectionwidth`, `fullsectionheight`, of type `integer` - The width and height of the section of the image for the full icon.
* `halfvalues`, of type `boolean` - Whether or not to use half-values, like the vanilla health bar does. Defaults to false if not provided.
* `halfu`, `halfv`, `halfsectionwidth`, `halfsectionheight` - The same as above, but for half-value icons. Not necessary if `halfvalues` is false.
* `showempty`, of type `boolean` - Whether to use an icon for empty icons or not. If false, no icons are rendered for empty icons. Defaults to false if not provided.
* `emptyu`, `emptyv`, `emptysectionwidth`, `emptysectionheight` - The same as abuve, but for empty icons. Not necessary if `showempty` is false.
* `source`, of type `resource` - The image to draw icons from.
* `texturewidth`, `textureheight`, of type `integer` - The dimensions of the image.
* `data`, of type `decimal` - An expression representing the value of the icon bar's data.
* `datamax`, of type `decimal` - The maximum value for the `data` expression.
* `count`, of type `integer` - The number of icons to draw.
* `spacing`, of type `integer` - The number of spaces to draw between each icon.

# Rendering Under HUD #
Additionally, all components support a boolean property called `underhud`, which tells RPHud to render the element underneath the vanilla HUD elements. It defaults to false, but it might be useful to enable this in some cases (such as when drawing blood splatter; you don't want it to cover up important stuff like the hotbar).

# Stopping a Component from Rendering #
All components also support a decimal property called `renderif`, which tells RPHud to not render the given component if the property evaluates to (or reasonably close to) zero. For example, if I want a rectangle to only be drawn if the player is at less than 50% health, it can be done like this:
```r
- components -
rect
    x        = 0
    y        = 0
    width    = 24
    height   = 24
    colour   = rgb(255, 0, 0)
    # Only render if hp is less than or equal to (hpmax / 2)
    renderif = lte(hp, hpmax / 2)
end
```