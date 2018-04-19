`Palettes` are collections of colors used to draw Animations and Canvases.

## Contents
1. [Creating a Palette](#creating-a-palette)
2. [Using a Palette](#using-a-palette)
3. [Changing Colors](#changing-colors)

## Creating a Palette

Creating a Palette requires an array of `Colors::RGB` values, as well as the number of colors in the array.

**Tip:** Palettes can store up to 255 colors.

```c++
const int num_colors = 3;
Colors::RGB colors[num_colors] = {
  {255, 0, 0},
  {0, 255, 0},
  {0, 0, 255}
};
Palette* palette = new Palette(colors, num_colors);
```

## Using a Palette

Palettes are used in `Animations` and `Canvases`. You can assign a Palette by calling each component's `set_palette()` method.

```c++
animation->set_palette(new Palette(ColorPresets::Rainbow, 7));
```

To retrieve a specific color from the Palette, use `get_color_at_index(int index)` and provide the index of the desired color.

## Changing Colors

Use `set_colors()` to swap a Palette's color array for a new one.
