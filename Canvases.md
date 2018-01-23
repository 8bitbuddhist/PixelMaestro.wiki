Canvases let you draw custom shapes and images onto a Section. Canvases can also display animated images.

## Contents
1. [Canvas Types](#canvas-types)
2. [Creating a Canvas](#creating-a-canvas)
	1. [Setting PaletteCanvas Colors](#setting-palettecanvas-colors)
3. [Animating a Canvas](#animating-a-canvas)
	1. [Switching Frames](#switching-frames)
4. [Drawing Shapes](#drawing-shapes)
	1. [Lines](#lines)
	2. [Rectangles](#rectangles)
	3. [Text](#text)
	4. [Triangles](#triangles)
	5. [Clearing the Canvas](#clearing-the-canvas)

## Canvas Types
There are three types of Canvases: `ColorCanvas`, `PaletteCanvas`, and `AnimationCanvas`. A `ColorCanvas` works like a traditional image editor: you choose the shape you want to draw and the color to draw it in, and the Canvas draws the shape in that color.

![Color Canvas](images/color-canvas.png)

_A `ColorCanvas` (the concentric red, green, and blue circles and text) with a `RadialAnimation` in the background._

A `PaletteCanvas` is similar to a `ColorCanvas`: you can draw shapes using colors that you select. The difference is that the Canvas works off of a color palette similar to an Animation. You specify the colors in the palette when creating the Canvas (or by using `PaletteCanvas::set_colors()`), and specify the color by its index in the palette. This limits the number of colors in the image to 255, but this also reduces memory requirements compared to `ColorCanvases`.

![Palette Canvas](images/palette-canvas.png)

_A `PaletteCanvas` with its associated palette._

An `AnimationCanvas` "draws" an image using the Section's underlying Animation. That is, instead of drawing a color, you're actually drawing the Animation onto the Canvas. For example, if the Section is running a `Blink` Animation, the Section will blink the pattern drawn on the Canvas.

![Animation Canvas](images/animation-canvas.png)

_An `AnimationCanvas` drawn over a vertical `RadialAnimation`._

## Creating a Canvas
Create a new Canvas by calling `Section::set_canvas(CanvasType::Type, num_frames)`, where `num_frames` is the number of frames animated (defaults to 1).

**Note**: New Canvases are completely blank.

```c++
ColorCanvas* canvas = static_cast<ColorCanvas*>(section->set_canvas(CanvasType::ColorCanvas));
```

If you want to animate the image, set the number of frames to 2 or higher. Frames are described in more detail in the section [Animating a Canvas](#animating-a-canvas).

```c++
int num_frames = 10;
section->set_canvas(CanvasType::ColorCanvas, num_frames);
```

### Setting PaletteCanvas Colors
PaletteCanvases require a color palette before you can draw anything on them. Use `PaletteCanvas::set_colors(Colors::RGB* colors, uint8_t num_colors)` to set the palette.

```c++
PaletteCanvas* canvas = static_cast<PaletteCanvas*>(section->set_canvas(CanvasType::PaletteCanvas));
canvas->set_colors(ColorPresets::COLORWHEEL, 12);
```

## Animating a Canvas
You can create your own custom animations using a Canvas. Compared to [Section Animations](Animations.md), animated Canvases allow for a much greater degree of customization and control.

The area that you draw on a Canvas is called a `frame`. A frame is an independent drawing surface the same size and shape as the Pixel grid. When a Canvas has more than one frame, it cycles through each frame on a customizable interval, essentially turning it into a video player.

You can specify the number of frames when calling `Section::set_canvas()`. Omitting this value defaults to a single frame. You can also change the number of frames in an existing Canvas using `Canvas::set_num_frames()`, but bear in mind this will delete the current frame set. You can set the amount of time (in milliseconds) between frames using `Canvas::set_frame_timing(milliseconds)`.

### Switching Frames
When switching through multiple frames, the Canvas keeps track of the _active frame_, which is the frame currently being displayed. When calling one of the `draw()` methods detailed under [Drawing Shapes](#drawing-shapes), the Canvas draws to the active frame. To draw on a different frame, first switch to that frame using `set_current_frame_index(index)`. You can also use `next_frame()` to switch to the next available frame (or to the first frame if you're currently on the last frame). To get the index of the current frame, use `get_current_frame_index()`.

## Drawing Shapes
Canvases provide several `draw()` methods for various shapes and patterns. Each method requires a starting point (as x and y coordinates), an ending point (or size), and any extra parameters specific to the method.

Canvases use a Cartesian coordinate system. The origin (0, 0) is at the top-left corner of the grid, with positive values moving to the right and down. For example, (5, 10) means 5 pixels to the right and 10 pixels down.

#### Drawing in Color
ColorCanvases and PaletteCanvases require you to specify the color to draw shapes in. You pass the color as a parameter in the appropriate `draw()` method. For ColorCanvases, pass a `Colors::RGB` object of the color you want to use.

For PaletteCanvases, colors are identified by their index in the Canvas' color palette (set using `PaletteCanvas::set_colors()`). If you know the index you can pass it directly, or if you know the color but don't know it's index you can use `PaletteCanvas::get_color_index(Colors::RGB* color)` to look up the index based on the color.

### Lines
The `draw_line` method draws a line from one point to another. Enter the coordinate where the line starts and the coordinate where the line ends.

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
The `draw_rect()` method draws a basic non-rotated rectangle with the specified origin, size, and whether to `fill` the box or just draw the outline.

```c++
// Draw the outline of a 10 x 10 rectangle
bool fill = false;
canvas->draw_rect(0, 0, 10, 10, fill);
```

### Text
The `draw_text()` method draws strings of text in various fonts. Specify the origin, a `Font`, and the `text` to display.

```c++
// Draws "PixelMaestro" at the Canvas' origin
Font *font = new Font5x8();
canvas->draw_text(0, 0, font, "PixelMaestro");
```

PixelMaestro uses bitmap fonts. All fonts inherit from the [Font class](../src/canvas/fonts/font.h). For an example, see the included [5x8 font](../src/canvas/fonts/font5x8.h).

### Triangles
The `draw_triangle()` method draws a triangle with the three specified coordinates. You can also `fill` the triangle, or just draw an outline.

```c++
// Draws a filled in right-angle triangle 10 pixels high and 10 pixels wide
canvas->draw_triangle(0, 0, 10, 0, 0, 10, true);
```

### Clearing the Canvas
Use `clear()` to erase the entire Canvas (including all frames). You can clear a single Pixel using the `erase()` method. Note that once you clear the Canvas, there's no way to recover your drawings.
