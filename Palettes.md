`Palettes` are groups of colors used to draw Animations, Canvases, and other color-based components.

## Contents
1. [Creating a Palette](#creating-a-palette)
2. [Using a Palette](#using-a-palette)
3. [Changing Colors](#changing-colors)

## Creating a Palette

Creating a Palette requires an array of `Colors::RGB` values, as well as the size of the array.

**Tip:** Palettes can store up to 256 colors.

```c++
Palette* palette = new Palette(ColorPresets::Colorwheel, 12);
```

The optional third parameter, `delete_colors_on_destruction`, specifies whether or not to clear the color array from memory when the Palette is deleted. If the color array was dynamically allocated using `new`, setting this to `true` will prevent a memory leak. However, if the color array was already defined somewhere else (e.g. in ColorPresets), you should leave this as `false`.

## Using a Palette

Palettes are used in `Animations` and `PaletteCanvases`. These objects will not function unless they have been assigned a Palette. You can assign a Palette by calling each component's `set_palette()` method.

```c++
animation->set_palette(new Palette(ColorPresets::Rainbow, 7));
```

To retrieve a specific color from the Palette, use `get_color_at_index(int index)` and provide the index of the desired color.

## Changing Colors

Use `set_colors()` to swap the current color array for a new one. Note that this won't delete the old color array.
