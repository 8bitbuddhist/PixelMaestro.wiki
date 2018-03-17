Sections manage everything that interacts with the pixel grid. They bridge abstract components such as Animations and Canvases to the underlying Pixels. Each Section is managed by a Maestro.

## Contents
1. [Creating a Section](#creating-a-section)
2. [Interacting With Pixels](#interacting-with-pixels)
3. [Animating a Section](#animating-a-section)
4. [Displaying Custom Shapes and Patterns](#displaying-custom-shapes-and-patterns)
5. [Using Layers](#using-layers)
6. [Scrolling](#scrolling)
	1. [Offsetting](#offsetting)
7. [Retrieving Pixels and Colors](#retrieving-pixels-and-colors)
8. [Updating a Section](#updating-a-section)

## Creating a Section
When creating a Section, define the layout of its Pixel grid in the constructor. The Section automatically allocates the required Pixels. The following example creates a Section with a grid 20 Pixels wide and 10 Pixels tall.

```c++
Section section = Section(20, 10);
```

Alternatively:
```c++
Point dimensions(20, 10);
Section section = Section(dimensions);
```

Next, assign the Section to a Maestro using `Maestro::set_sections(sections, num_sections)`. If you only need to create one Section, you can fast-track this process by initializing the Maestro using `Maestro(columns, rows)`.

## Interacting With Pixels

Sections let you modify Pixels directly. `set_one()` lets you change an individual Pixel's color, while `get_pixel_color()` lets you retrieve a Pixel's color. Note that components such as Animations and Canvases may overwrite any colors you set using `set_one()`.

```c++
Colors::RGB blue = {0, 0, 255};
section->set_one(0, 0, &blue);
```


## Animating a Section
You can display complex color animations on a Section. For more information, see the [Animation](Animations) document.

## Displaying Custom Shapes and Patterns
You can draw custom shapes and patterns onto a Section using a Canvas. For more information, see the [Canvas](Canvases) document.

## Using Layers
A Layer is a second Section overlaid onto an existing Section. Both Sections run independently of each other, but their color outputs are combined. When you retrieve a Pixel's color from the base Section, it merges the color with the color of the corresponding Pixel from the Layer. This lets you create multi-layered animations, drawings, and effects.

**Tip:** You can learn more about color merging in the [Colors](Colors) document.

![Layers](images/layer-example.png)
_Layering Section 2 (center) on top of Section 1 (left) using the alpha MixMode results in Section 3 (right)._

Create a Layer by calling `Section::set_layer()`. You will need to specify the `MixMode` used to combine the colors from the Layer, and optionally an `alpha` value which determines how much the Layer's colors are blended with the base's colors. This returns a new Layer instance containing the Layer's parameters and the new Section managed in the Layer. You can access this Section using `Section::get_layer()->section`.

Since any Section can have a Layer, you can theoretically stack an unlimited number of Layers by calling the Layered Section's `set_layer()` method. For example, to add three Layer levels, use `Section::set_layer()->section->set_layer()->section->set_layer()`.

```c++
Section base = Section(10, 10);
...
// Creates a new Layer and sets its Animation.
// The final color will be 50% of the base color and 50% of the overlaid color.
Layer* layer = base.set_layer(Colors::MixMode::ALPHA, 127);
Animation* layer_animation = layer->section->set_animation(AnimationType::RadialAnimation);
layer_animation->set_palette(new Palette(ColorPresets::Colorwheel, 12));
```

## Scrolling

Scrolling shifts the contents of the pixel grid, making it appear as if the grid's contents are moving. Use `set_scroll()` to define the scroll interval and direction along the x and y axes. The scroll interval is the amount of time it takes for the Section to return to its starting position. You can set the scroll interval separately for the x and y axes.

Scrolling on the x axis moves the grid from right to left, and scrolling on the y axis moves the grid from bottom to top. You can reverse the scroll direction on either axis by appending `true` or `false` to `set_scroll()`.

**Tip:** The apparent scrolling speed changes relative to the size of the grid. A 10x10 grid will appear to scroll much slower than a 50x50 grid even if they both have the same scroll interval. This is because the 50x50 grid needs to cover 50 pixels in the same amount of time that the smaller grid only needs to cover 10.

The following example completes a scroll to the right every 2000 milliseconds and 1 scroll down every 1000 milliseconds.

```c++
section->set_scroll(2000, 1000, false, true);
```

To disable scrolling on either axis, set its scroll rate to 0. You can also completely disable scrolling by calling `remove_scroll()`

**Note:** Disabling scrolling will stop the grid in its current location. If you want to move the grid back to the center, set its [offset](#offsetting) to 0.

### Offsetting

`offset` shifts the Section from it's center by the specified number of Pixels.

**Note:** If scrolling is enabled, the offset values will be overridden on each update.

```c++
section->set_offset(5, 1);
```

## Retrieving Pixels and Colors

You can fetch the current color of any Pixel using `Section::get_pixel_color(x, y)`. This takes the Pixel's current color, mixes in the Canvas and Layer colors (if set), and returns an RGB value which you can forward to your output device.

You can also retrieve a Pixel's color using `Maestro::get_pixel_color(section, x, y)`. You should use this method if you set any Maestro parameters such as a global brightness level.

## Updating a Section

To update a Section, call the `Section::update(runtime)` method. This updates the Section along with any objects managed by the Section including the Animation, Canvas, Pixels, and Layers (including nested Layers). Calling `Maestro::update()` automatically calls this method for you.

```c++
section.update(runtime);
```
