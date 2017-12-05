Animations are frequently changing patterns displayed on a Section. Animations work by applying a set of colors (a `Palette`) to individual pixels in the Section. The Animation calculates which color to apply to each individual Pixel based on the Animation's rules. This process repeats on each update, and when performed in rapid succession gives the appearance of a single fluid animation across the Section.

![Plasma Animation](images/plasma-animation.png)

_A Plasma Animation._

Each redraw of an Animation is called a _cycle_. The number of cycles depends on the Animation, but typically it's equal to the number of colors in the Palette. After the last cycle completes, the Animation loops back to the first cycle and starts over. Different animations have different cycle counts depending on their behavior: for example, `Solid` has one cycle (on), `Blink` has two cycles (on and off), and `Wave` has a cycle count equal to the number of colors in the palette (one cycle per color).

## Contents
1. [Animation Types](#animation-types)
2. [Creating an Animation](#creating-an-animation)
	1. [Setting the Color Palette](#setting-the-color-palette)
	2. [Additional Options](#additional-options)
3. [Setting the Orientation](#setting-the-orientation)
4. [Changing the Animation Speed](#changing-the-animation-speed)
5. [Toggling Fading](#toggling-fading)

## Animation Types

|Name|Description|Supported Orientations|
|---|---|---|
|Solid|Displays the Palette without changing.|Horizontal<br/>Vertical|
|Blink|Cycles between the Solid animation and off.|Horizontal<br/>Vertical|
|Cycle|Cycles the entire grid through each of the colors stored in the Palette.|None|
|Wave|Similar to the Solid animation except the colors move across the grid.|Horizontal<br/>Vertical|
|Merge|Converges the Palette into the center of the Section.|Horizontal<br/>Vertical|
|Random|Changes each pixel to a random color in the Palette.|None|
|Sparkle|Activates random pixels on each cycle and turns the others off.|Horizontal<br/>Vertical|
|Radial|Radiates the Palette from the center of the grid in a series of concentric circles.|Horizontal<br/>Vertical|
|Mandelbrot|Displays a [Mandelbrot set](https://en.wikipedia.org/wiki/Mandelbrot_set) with colors radiating from the center.|Horizontal<br/>Vertical|
|Plasma|Displays a plasma effect.|None|
|Lightning|Displays lightning bolts arcing from one end of the grid to the other.|Horizontal<br/>Vertical|

## Creating an Animation
To create an animation, use `Section::set_animation()`. You will need to specify the animation type and a color palette.

```c++
#include "colorpresets.h"
#include "core/section.h"

Section section(10, 10);
Animation* animation = section.set_animation(AnimationType::Blink, ColorPresets::COLORWHEEL, 12);
```

Some animations (such as Sparkle) support additional parameters. You can set these parameters by calling methods specific to that animation (e.g. `SparkleAnimation::set_threshold()`).

```c++
Section section(10, 10);
SparkleAnimation* animation = static_cast<SparkleAnimation*>(section.set_animation(AnimationType::Sparkle, ColorPresets::COLORWHEEL, 12));
animation->set_threshold(50);
```

### Setting the Color Palette
All animations require a color palette. The palette provides the set of colors that the animation uses. You can set the palette when calling `Section::set_animation()` or by using `Animation::set_colors()`. A palette can have up to 256 colors.

The following example sets a palette of three colors: red, green, and blue. Depending on the animation, one of these colors (or a mix) will be displayed in each Pixel.
```c++
Colors::RGB colors[] = {Colors::RED, Colors::GREEN, Colors::BLUE};
animation->set_colors(colors, 3);
```

**Tip:** You can find pre-defined palettes in the `ColorPresets` class.

## Setting the Orientation
The orientation determines the direction (vertical or horizontal) that the Animation moves in. You can change the orientation using `Animation::set_orientation()`. Some Animations (such as Cycle) don't support orientations. Animations are horizontal by default.

```c++
Animation* animation = new WaveAnimation();
animation->set_orientation(Animation::Orientations::VERTICAL);
```

## Changing the Animation Speed
You can set the animation's speed via the `set_timing()` method. Speed is the amount of time (in milliseconds) that a single cycle takes to finish. For example, an Animation with 5 cycles and a speed of 100 will take 500ms (5 * 100) to complete, while the same animation with a speed of 500 will take 2500ms (5 * 500) to finish.

You can also set a pause interval. Pause is the amount of time (in milliseconds) that the Animation waits before starting a new cycle. For example, consider an Animation with a speed of 500ms. Normally the Animation would run over the course of the entire 500ms. But if you set a pause interval of 300ms, the Animation won't start until 300ms have passed. This makes the Animation rush to complete the cycle in the last 200ms.

**Note**: Pause only works when fading is enabled.

### Toggling Fading
By default, Pixels fade between animation cycles. Disabling fading causes color changes to occur instantly at the end of the cycle.
```c++
animation->set_fade(false);
```
