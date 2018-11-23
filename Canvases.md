Canvases let you draw custom shapes and images onto a Section, similar to an image editor.

## Contents
1. [Overview](#overview)
2. [Creating a Canvas](#creating-a-canvas)
	1. [Setting a Palette](#setting-a-palette)
3. [Animating a Canvas](#animating-a-canvas)
	1. [Frames](#frames)
	2. [Switching Frames](#switching-frames)
4. [Drawing Shapes](#drawing-shapes)
	1. [Lines](#lines)
	2. [Rectangles](#rectangles)
	3. [Text](#text)
	4. [Triangles](#triangles)
	5. [Clearing the Canvas](#clearing-the-canvas)

## Overview

A `Canvas` is a free drawing surface overlaying a Section. You can draw objects, text, and other shapes similar to an image editor. Using a [`Palette`](Palettes), you simply choose a shape to draw and the color to draw it in, and the Canvas draws the shape in that color.

![Canvas](images/palette-canvas.png)

_A `Canvas` with its associated palette._

By default, `Canvases` have transparent backgrounds. This means you can have a `Canvas` with an [`Animation`](Animations) rendered behind it. Even though `Palettes` support up to 256 colors, `Canvases` can only access the first 255. The last color is reserved for transparency.

**Tip:** `Palettes` can be used for both `Animations` and `Canvases`.

## Creating a Canvas

Create a new Canvas by calling `Section::set_canvas(uint16_t num_frames)`, where `num_frames` is the frame count for [animated canvases](#animating-a-canvas). Leave this blank to create a Canvas with a single frame.

```c++
// Declare a new Canvas with a single frame
Canvas* canvas = section->set_canvas();
```

To create an animated `Canvas`, set the number of frames to 2 or more. Frames are described in more detail in the section [Animating a Canvas](#animating-a-canvas).

```c++
int num_frames = 10;
// Declare a new ColorCanvas with 10 frames
section->set_canvas(num_frames);
```

### Setting the Palette

Canvases require you to set a [`Palette`](Palettes.md). Use `Canvas::set_palette(Palette* palette)` to set the palette.

```c++
Canvas* canvas = section->set_canvas();
canvas->set_palette(&ColorPresets::Colorwheel_Palette);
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

When drawing a shape, you must specify the color that you want to draw in according to its index in the `Palette`. You provide this index as a parameter in the `draw()` method that you want to call.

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

**Note:** PixelMaestro uses bitmap fonts. All fonts inherit from the [Font class](../blob/master/src/canvas/fonts/font.h). For an example, see the included [5x8 font](../blob/master/src/canvas/fonts/font5x8.h).

### Triangles

The `draw_triangle()` method draws a triangle with the three specified coordinates. You can also `fill` the triangle, or just draw an outline.

```c++
// Draws a filled in right-angle triangle 10 pixels high and 10 pixels wide
canvas->draw_triangle(0, 0, 10, 0, 0, 10, true);
```

### Clearing the Canvas

Use `clear()` to erase the entire Canvas (including all frames). You can clear a single Pixel using the `erase()` method. Note that once you clear a Canvas, there's no way to recover its contents.
