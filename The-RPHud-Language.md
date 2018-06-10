# Overview #
RPHud's built-in language is a (mostly) stateless, declarative, functional, interpreted language designed to be simple for the novice programmer to read, write, and comprehend.

# Format #
A script has the following general format:
```r
- section header -
line
line

- section header -
line
```
As can be seen, scripts consist of several sections denoted by section headers, each of which contains some arbitrary number of lines. RPHud runs the script by reading each section separately and handling each line based on the section the line is in.

# Comments #
RPHud also allows comments to be placed in code for improved readability, as such:
```r
#####
# Definitions section
#####
- definitions -
# A pretty nice-looking blue colour
blue = rgb(33, 150, 243)
```
Comments allow you to annotate your code. They're denoted by a `#` symbol at the beginning of a line, which tells RPHud to ignore that line while reading the code.

# Sections #
### `- cancels -` ###
The cancels section tells RPHud which vanilla HUD elements to disable. Each element type goes on its own line, as such:
```r
- cancels -
# Hides the health bar
health
# Hides the hunger bar when it's full
food = gt(food, 19)
```
Conditional cancels are also possible by using the syntax `element = condition`. The condition is evaluated to test whether the element should be cancelled or not - nonzero numbers cause cancellation while zero retains the element.

The available elements to be disabled are as follows:
* `all` - All HUD elements
* `helmet` - The pumpkin helmet overlay
* `portal` - The swirly effect created by nether portals
* `crosshairs` - The crosshairs
* `boss health` - The boss healthbar
* `armor` - The armour bar
* `health` - The health bar
* `food` - The hunger bar
* `air` - The oxygen bar
* `hotbar` - The hotbar
* `experience` - The XP bar and level counter
* `text` - Debug info, fps counter, etc.
* `health mount` - The health bar for animals you're riding
* `jump bar` - The jump bar for horses
* `chat` - The chat
* `player list` - The tab list
* `debug` - F3 debug info

### `- definitions-` ###
Allows you to define variables for convenience, as such:
```r
- definitions -
# Percentage of HP left
hp_percent = hp / hp_max

# A pretty decent colour
cool_col = rgb(68, 234, 57)

# System time in seconds
sys_seconds = systime / 1000
```
Variable names must be a combination of letters, numbers, and underscores. Anything else will cause your script to crash. For more info on valid expressions for definitions check out the Expressions page on the wiki.

### `- components -` ###
Allows you to define new components to display, as such:
```r
- components -
# A text component that tells you how cool the pack is
text
    align  = top-left
    x      = 6
    y      = 6
    text   = SuperCoolPack(tm) 1.0.0
    colour = rgb(255, 255, 255)
end

# A health bar with a cool colour
rect
    align  = top-right
    x      = 6
    y      = 6
    width  = hp_percent * 128
    height = 10
    colour = cool_col
end
```
As can be seen, properties consist of an opening tag, followed by one or more properties, then an `end` tag. For example, the `text` component above has the properties `align`, `x`, `y`, `text`, and `colour`. Each property has its own type, and the type of a property defines how it can be assigned. For example, `x` has a type of `integer`, which means it can be assigned from an integer value, such as `6`. `text` has a type of `text`, which means it can be assigned from a string of letters, such as `SuperCoolPack(tm) 1.0.0`. For more information on types, check out the Types page on the wiki.

### `- imports -` ###
The imports section tells RPHud to read another script file, as such:
```r
- imports -
other_code.rphud
more_other_code.rphud
code/code_in_subfolder.rphud
```
The provided script files should be placed under the `assets/rphud` folder, next to the original `main.rphud` file.