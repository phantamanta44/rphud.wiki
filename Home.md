# What is RPHud? #
RPHud is a mod that modifies the in-game HUD based on a text file provided by a resource pack. This allows resource pack authors to make changes to the UI that previously weren't possible without writing an entire mod.

# What exactly can RPHud do? #
It gives resource pack authors the capability to remove existing HUD elements as well as introduce new ones with a high degree of customizability. For instance, by drawing a `rect` (i.e. rectangle) that changes its size based on the player's health, we can create a health bar as such:
```r
- components -
rect
    align  = top-right
    x      = 8
    y      = 8
    width  = 128 * (hp / hp_max)
    height = 6
    colour = rgb(0, 255, 0)
end
```
As you can see, the language has been designed to be readable and writable by even novice programmers. With just a rudimentary understanding of higher mathematics, anybody can create complex UIs by combining simple components such as `rect`s.

# What inspired the creation of RPHud? #
Probably just intense boredom.