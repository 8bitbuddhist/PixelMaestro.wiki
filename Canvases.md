Canvases let you draw custom shapes and images onto a Section, similar to an image editor.

## Contents
1. [Canvas Types](#canvas-types)
2. [Creating a Canvas](#creating-a-canvas)
	1. [Setting PaletteCanvas Colors](#setting-palettecanvas-colors)
3. [Animating a Canvas](#animating-a-canvas)
	1. [Frames](#frames)
	2. [Switching Frames](#switching-frames)
4. [Drawing Shapes](#drawing-shapes)
	1. [Lines](#lines)
	2. [Rectangles](#rectangles)
	3. [Text](#text)
	4. [Triangles](#triangles)
	5. [Clearing the Canvas](#clearing-the-canvas)

## Canvas Types

PixelMaestro provides multiple different Canvas types: `ColorCanvases`, `PaletteCanvases`, and `AnimationCanvases`. Each Canvas is interacted with in different ways and result in different outputs.

A `ColorCanvas` works similar to a traditional image editor. You choose the shape you want to draw and the color to draw it in, and the Canvas draws the shape in that color.

![Color Canvas](images/color-canvas.png)

_A `ColorCanvas` over a black background._

A `PaletteCanvas` is like a `ColorCanvas` in that you draw shapes using colors that you select. The difference is that a `PaletteCanvas` works off of [`Palettes`](Palettes), just like an [`Animation`](Animations). You set the Palette when creating the Canvas (or by using `PaletteCanvas::set_colors(Palette* palette)`), then pick a color to draw in based on its index in the Palette. This limits the number of colors in the image to 255\*, but this also significantly reduces the amount of memory required when compared to `ColorCanvases`.

_\* Actually 256, but the 256th color is reserved for missing/invalid colors, which appear as black._

![Palette Canvas](images/palette-canvas.png)

_A `PaletteCanvas` with its associated palette._

An `AnimationCanvas` draws an image using the Section's Animation. That is, instead of drawing a color, it shows the Section's currently running Animation. Imagine that the Canvas is layered over the Animation, and drawing is equivalent to poking holes in the Canvas.

![Animation Canvas](images/animation-canvas.png)

_An `AnimationCanvas` drawn over a `RadialAnimation`._

![Animated animation Canvas](images/animation-canvas.gif)

_An `AnimationCanvas` in motion._

## Creating a Canvas

Create a new Canvas by calling `Section::set_canvas(CanvasType type, uint16_t num_frames)`. `type` is the type of the Canvas you want to create, and `num_frames` is the number of frames allocated (used for [Canvas animations](#animating-a-canvas)).

```c++
// Declare a new ColorCanvas
ColorCanvas* canvas = static_cast<ColorCanvas*>(section->set_canvas(CanvasType::ColorCanvas));
```

If you want to animate the Canvas, set the number of frames to 2 or more. Frames are described in more detail in the section [Animating a Canvas](#animating-a-canvas).

```c++
int num_frames = 10;
// Declare a new ColorCanvas with 10 frames
section->set_canvas(CanvasType::ColorCanvas, num_frames);
```

### Setting PaletteCanvas Colors

PaletteCanvases require you to set a [`Palette`](Palettes.md). Use `PaletteCanvas::set_palette(Palette* palette)` to set the palette.

```c++
PaletteCanvas* canvas = static_cast<PaletteCanvas*>(section->set_canvas(CanvasType::PaletteCanvas));
canvas->set_palette(new Palette(ColorPresets::Colorwheel, 12));
```

## Animating a Canvas

You can display animations on a Canvas. These animations are completely separate from [Section Animations](Animations.md) and allow for a much greater degree of customization and control. However, unlike Section Animations, Canvas animations are not automatically generated and need to be drawn manually.

### Frames

The area that you draw on a Canvas is called a `frame`. A frame is an independent drawing surface the same size and shape as the Pixel grid. When a Canvas has more than one frame, it cycles through each frame on a timed interval. This essentially turns it into a video player.

You can specify the number of frames when calling `Section::set_canvas()`. Omitting this value defaults to a single frame. You can also change the number of frames in an existing Canvas using `Canvas::set_num_frames()`, but bear in mind this will delete the current frame set. You can set the amount of time (in milliseconds) between frames using `Canvas::set_frame_timer(milliseconds)`.

### Switching Frames

When switching through multiple frames, the Canvas tracks the frame currently being displayed as the _active frame_. When calling one of the `draw()` methods detailed under [Drawing Shapes](#drawing-shapes), the Canvas draws directly to the active frame. To draw on a different frame, switch to the frame first using `set_current_frame_index(index)`. You can also use `next_frame()` to switch to the next available frame (or to the first frame if you're currently on the last frame). To get the index of the current frame, use `get_current_frame_index()`.

## Drawing Shapes

You can draw on a Canvas using one of the available `draw()` methods. There are various draw methods to create shapes, patterns, and text. Each method requires a starting point (as x and y coordinates), an ending point (or size), and any extra parameters specific to the shape or pattern.

Canvases use a Cartesian coordinate system. The origin (0, 0) is at the top-left corner of the grid, with positive values moving to the right and down. For example, (5, 10) means 5 pixels to the right and 10 pixels down.

#### Drawing in Color

ColorCanvases and PaletteCanvases require you to specify the color to draw shapes in. You pass the color as a parameter in the appropriate `draw()` method.

For ColorCanvases, pass a `Colors::RGB` object of the color you want to use. For PaletteCanvases, pass the index of the color in the Canvas' Palette..

### Lines

The `draw_line()` method draws a line from one point to another. Enter the coordinate where the line starts and the coordinate where the line ends.

```c++
// Draw a 10 Pixel long diagonal line
canvas->draw_line(0, 0, 10, 10);
```

### Points

The `draw_point()` method draws a single point. You can erase the point using `erase()`.

```c++
// Draw a single point 5 pixels under the origin, then erase it.
canvas->draw_point(0, 5);
canvas->erase(0, 5);
```

### Rectangles

The `draw_rect()` method draws a basic non-rotated rectangle with the specified origin, size, and whether to `fill` the rectangle or just draw the outline.

```c++
// Draw the outline of a 10 x 10 rectangle
bool fill = false;
canvas->draw_rect(0, 0, 10, 10, fill);
```

### Text

The `draw_text()` method draws a string of text in various fonts. Specify the origin, a `Font`, and the `text` to display.

```c++
// Draws "PixelMaestro" at the Canvas' origin in a 5x8 font
Font *font = new Font5x8();
canvas->draw_text(0, 0, font, "PixelMaestro");
```

**Note:** PixelMaestro uses bitmap fonts. All fonts inherit from the [Font class](../src/canvas/fonts/font.h). For an example, see the included [5x8 font](../src/canvas/fonts/font5x8.h).

### Triangles

The `draw_triangle()` method draws a triangle with the three specified coordinates. You can also `fill` the triangle, or just draw an outline.

```c++
// Draws a filled in right-angle triangle 10 pixels high and 10 pixels wide
canvas->draw_triangle(0, 0, 10, 0, 0, 10, true);
```

### Clearing the Canvas

Use `clear()` to erase the entire Canvas (including all frames). You can clear a single Pixel using the `erase()` method. Note that once you clear a Canvas, there's no way to recover its contents.
