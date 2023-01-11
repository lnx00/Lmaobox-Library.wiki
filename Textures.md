### LNXlib.UI.Textures

Allows you to generate various types of textures.
Please note that generating textures is performance intensive and should only be done once when starting your script!

`size` is a table with 2 items: width and height

`color` is a table with 3 (or 4) entries: r, g, b (and optionally alpha)

## Functions

- `.LinearGradient(startColor, endColor, size)` Generates a linear gradient.
- `.Circle(radius, color)` Generates a circle texture with the given radius.