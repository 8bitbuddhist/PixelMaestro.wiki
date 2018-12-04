A Section is a logical representation of pixels laid out in a 2D grid. Sections act as a bridge for components such as [Animations](Animations) and [Canvases](Canvases) to interact directly with pixels. Each Section is managed by a [Maestro](Maestros).

## Contents
- [Contents](#contents)
- [Creating a Section](#creating-a-section)
- [Interacting With Pixels](#interacting-with-pixels)
- [Animating a Section](#animating-a-section)
- [Displaying Custom Shapes and Patterns](#displaying-custom-shapes-and-patterns)
- [Setting a Brightness Level](#setting-a-brightness-level)
- [Using Layers](#using-layers)
- [Scrolling](#scrolling)
	- [Offsetting](#offsetting)
- [Retrieving Pixels and Colors](#retrieving-pixels-and-colors)
- [Updating a Section](#updating-a-section)

## Creating a Section

Sections can be created in one of two ways: by declaring a `Section` object directly, or by declaring a Maestro while providing dimensions. In either case, you will need to specify the dimensions of the Section in terms of rows and columns.

When declaring a Section directly, you will need to assign the Section to a Maestro using `Maestro::set_sections(Section* sections, uint8_t num_sections)`. The following example creates and assigns two Sections: one 10 pixels wide and 20 pixels tall, and another 30 pixels wide and 40 pixels tall:

```c++
Section* sections[2] = {
	Section(10, 20),
	Section(30, 40);
}
Maestro maestro(sections, 2);
```

**Note:** A single Maestro can manage up to 256 Sections.

When passing dimensions to a Maestro, declare a Maestro and pass the number of rows and columns in the constructor. This automatically allocates a single Section (which is deleted when the Maestro's lifespan ends) with the dimensions specified.

```c++
Maestro maestro(10, 20);
```

## Interacting With Pixels

After calling the Section's constructor, the Section automatically allocates a [`Pixel`](Pixels) object for each pixel in the grid. Pixels are logically laid out in a 2D [Cartesian plane](https://en.wikipedia.org/wiki/Cartesian_coordinate_system), with the origin (0, 0) starting in the top-left corner and increasing as you move to the right and down. For example, the coordinates (3, 5) represent 3 Pixels to the right and 5 Pixels down. This is important for setting and accessing the color of individual Pixels later on.

To set a Pixel's color, use `Section::set_one(uint8_t x, uint8_t y, Colors::RGB* color)`. To get a Pixel's color, use `Section::get_pixel_color(uint8_t x, uint8_t y)`. Note that if an Animation is set, it will likely overwrite any colors you set using `set_one()`.

```c++
Colors::RGB blue = {0, 0, 255};
section->set_one(3, 5, &blue);
```

## Animating a Section

Animations let you display dynamic visual effects on a Section. To learn more see the [Animation](Animations) document.

## Displaying Custom Shapes and Patterns

Canvases let you draw custom shapes and patterns. To learn more, see the [Canvas](Canvases) document.

## Setting a Brightness Level

You can change the Section's brightness using `Section::set_brightness(uint8_t brightness)`. Brightness controls the luminosity of each Pixel. Brightness applies when using `Section::get_pixel_color()`, but now when retrieving a Pixel's color directly.

## Using Layers

A Layer is a second Section rendered on top of an existing Section. Each Section runs independently of the other, but the color output of the second Section is merged with the first. This lets you create and combine complex multi-layered effects.

**Tip:** Learn more about color merging in the [Colors](Colors) document.

![Layers](images/layer-example.png)
_Layering Section 2 (center) on top of Section 1 (left) using the alpha MixMode results in Section 3 (right)._

Create a Layer by calling `Section::set_layer(Colors::MixMode mix_mode, uint8_t alpha)`. The `MixMode` is the method used to combine the Layer's colors with those of the base Section. The `alpha` determines the percentage that the Layer's colors are blended with the base's colors, but only when using the alpha MixMode. This method returns a new Layer, which contains these parameters as well as the Layer's Section. You can access the Layered Section directly using `Section::get_layer()->section`.

Since any Section can have a Layer, you can stack a Layer on top of another Layer by calling `Layer::section->set_layer()`. For example, to add a second Layer, use `Section::get_layer()->section->set_layer(mix_mode, alpha)->section->set_layer(mix_mode_2, alpha_2)`.

```c++
Section base = Section(10, 10);
...
// Creates a new Layer and sets its Animation.
// The final color will be 50% of the base color and 50% of the overlaid color.
Layer* layer = base.set_layer(Colors::MixMode::Alpha, 127);
Animation* layer_animation = layer->section->set_animation(AnimationType::RadialAnimation);
layer_animation->set_palette(ColorPresets::Colorwheel_Palette);
```

## Scrolling

Scrolling shifts each Pixel across the Section, making it appear as if the entire Section is moving. Use `Section::set_scroll(uint16_t x_interval, uint16_t y_interval, bool x_reverse, bool y_reverse)` to define the scroll interval and direction along the x and y axes. The scroll interval is the amount of time it takes for the Section to complete a single scroll and return to its starting position. Reverse swaps the direction that Pixels move across the Section. By default, scrolling on the x axis moves the grid from right to left, and scrolling on the y axis moves the grid from bottom to top.

**Tip:** The apparent scrolling speed changes relative to the size of the grid. A 10x10 grid will appear to scroll much slower than a 50x50 grid even if they both have the same scroll interval. This is because the 50x50 grid needs to cover 50 pixels in the same amount of time that the smaller grid only needs to cover 10, even though they both complete at the same time.

This example scrolls to the right once every 2000 milliseconds and down once every 1000 milliseconds.

```c++
section->set_scroll(2000, 1000, false, true);
```

To disable scrolling on either axis, set its scroll rate to 0. You can also completely disable scrolling by calling `remove_scroll()`.

**Tip:** Disabling scrolling will stop the grid in its current location. If you want to move the grid back to the center, set its [offset](#offsetting) to 0.

### Offsetting

Offsetting shifts the Section from it's center by the specified number of Pixels. This is similar to [scrolling](#scrolling), except it's a one-time operation.

**Note:** If scrolling is enabled, the offset values will be overridden each time the Section updates.

```c++
section->set_offset(5, 1);
```

## Retrieving Pixels and Colors

You can fetch the current color of any Pixel using `Section::get_pixel_color(uint16_t x, uint16_t y)`. This takes the Pixel's current color, mixes in the Canvas and Layer colors (if set), applies the Section's brightness level, and returns an RGB value which you can forward to your output device.

You can also retrieve a Pixel's color using `Maestro::get_pixel_color(uint8_t section_index, uint16_t x, uint16_t y)`.

## Updating a Section

To update a Section, call `Section::update(uint32_t runtime)`. This updates the Section along with any objects managed by the Section including the Animation, Canvas, Pixels, and Layers. However, you should use `Maestro::update()`, which automatically calls this method for you.

```c++
section.update(millis());
```
