`Animations` are visual effects rendered onto a [`Section`](Sections). Each Animation has a different pattern that it displays. On each update, the Animation draws a new frame of the pattern and sets each [`Pixel`](Pixel) to the appropriate color. This process repeats continuously, creating a continuous motion.

## Contents
1. [Animation Types](#animation-types)
2. [Creating an Animation](#creating-an-animation)
	1. [Setting the Color Palette](#setting-the-color-palette)
	2. [Additional Options](#additional-options)
	3. [Animation Cycles](#animation-cycles)
3. [Setting the Orientation](#setting-the-orientation)
4. [Changing the Animation Timing](#changing-the-animation-timing)
5. [Toggling Fading](#toggling-fading)

## Animation Types

The following animation types are available:

|Name|Preview|Description|Supported Orientations|Number of Cycles|Reversible|
|---|---|---|---|---|---|
|Blink|![Blink animation preview](images/animation-blink.gif)|Cycles between the Solid Animation and off.|Horizontal<br/>Vertical|2||
|Cycle|![Cycle animation preview](images/animation-cycle.gif)|Cycles the entire grid through each of the colors stored in the Palette.||[Palette size]|X|
|Fire|![Fire animation preview](images/animation-fire.gif)|Displays a fire with rising smoke.|Horizontal|||
|Lightning|![Lightning animation preview](images/animation-lightning.gif)|Displays lightning bolts arcing from one end of the grid to the other.|Horizontal<br/>Vertical|||
|Mandelbrot|![Mandelbrot animation preview](images/animation-mandelbrot.gif)|Displays a [Mandelbrot set](https://en.wikipedia.org/wiki/Mandelbrot_set) with colors radiating from the center.|Horizontal|[Palette size]|X|
|Plasma|![Plasma animation preview](images/animation-plasma.gif)|Displays a plasma effect.||[Palette size]|X|
|Radial|![Radial animation preview](images/animation-radial.gif)|Radiates the Palette from the center of the grid in a series of concentric circles.|Horizontal<br/>Vertical|[Palette size]|X|
|Random|![Random animation preview](images/animation-random.gif)|Sets each Pixel to a random Palette color.||||
|Solid|![Solid animation preview](images/animation-solid.png)|Displays the Palette as it is without changing.|Horizontal<br/>Vertical|1||
|Sparkle|![Sparkle animation preview](images/animation-sparkle.gif)|Activates a select number of random pixels.|Horizontal<br/>Vertical|||
|Wave|![Wave animation preview](images/animation-wave.gif)|Scrolls the Palette across the Section.|Horizontal<br/>Vertical|[Palette size]|X|

## Creating an Animation

Animations are managed by [`Sections`](Sections). To create an Animation, use `Section::set_animation(AnimationType type, bool preserve_settings)`. The `AnimationType` is the type of Animation you want to create. When switching from one Animation to another, `preserve_settings` copies the old Animation's settings to the new Animation.

**Tip:** Animations automatically scale to the Section, so you can use any Animation with any grid size or layout.

Animations require you to provide a set of colors for it to use (called a [`Palette`](Palettes)). These colors determine the Animation's output. To set a Palette, use `Animation::set_palette()`. An Animation won't run until it has a Palette set.

```c++
#include "core/palette.h"
#include "core/section.h"

Section section(10, 10);
// Create a blink Animation
Animation* animation = section.set_animation(AnimationType::Blink, false);
animation->set_palette(&ColorPresets::Colorwheel_Palette);
```

If the Section already has an Animation, `set_animation()` replaces the existing Animation. If you want to retain the old Animation's properties (such as its Palette, orientation, and timing), set `preserve_settings` to true. Leaving this parameter omitted defaults to `false`.

```c++
// Set a blink Animation
Animation* old_animation = section.set_animation(AnimationType::Blink);
old_animation->set_palette(&ColorPresets::Colorwheel_Palette);
old_animation->set_timer(500);
old_animation->set_fade(false);
old_animation->set_orientation(Animation::Orientations::VERTICAL);

// Set a wave Animation and inherit the Palette, timer, fade, and orientation of the blink Animation.
Animation* new_animation = section.set_animation(AnimationType::Wave, true);
```

### Setting the Color Palette

The color palette sets the colors that the Animation uses to animate each Pixel. The following example sets a Palette of three colors: red, green, and blue. Depending on the Animation, one of these colors (or a mix) will be displayed on each Pixel.

```c++
Colors::RGB colors[] = {Colors::RED, Colors::GREEN, Colors::BLUE};
animation->set_palette(new Palette(colors, 3));
```

**Tip:** You can find pre-defined colors and Palettes in the `ColorPresets` class.

### Setting Additional Options

Some Animations support additional parameters. You can set these parameters by calling methods specific to that Animation (e.g. `SparkleAnimation::set_threshold()`).

```c++
Section section(10, 10);
// Create a Sparkle Animation
Animation* animation = section.set_animation(AnimationType::Sparkle);
// Set the Sparkle Animation's threshold to 20%
static_cast<SparkleAnimation*>(animation)->set_threshold(51);
```

|Animation|Option Name|Description|
|---|---|---|
|Fire|Multiplier|The scale of the flames rising through the grid.|
|Lightning|Bolts|The number of bolts displayed on each cycle.|
|Lightning|Fork Chance|The chance for a bolt to create a fork.|
|Lightning|Drift|The direction and amount that a bolt will travel in during its arc.|
|Radial|Resolution|The width of each "spoke" when oriented vertically.|
|Plasma|Resolution|The detail level of each plasma orb.|
|Plasma|Size|The size of each plasma orb.|
|Sparkle|Threshold|The chance for any one Pixel to be activated.|
|Wave|Mirror|Whether to mirror the wave across the axis that it's traveling on.|
|Wave|Skew|How far each row is offset from the previous row.|

### Animation Cycles

Each Animation is made up of multiple individual steps called _cycles_. The number of cycles varies by Animation, but it's typically equal to the number of colors in the Palette. For example, the `Solid` Animation has one cycle (on), `Blink` has two cycles (on and off), and `Wave` has as many cycles as Palette colors (one cycle per color). Randomly generated Animations (e.g. `Sparkle`) don't use cycle counts and instead generate a brand new pattern for each cycle. After the last cycle completes, the Animation starts over from the beginning.

## Setting the Orientation

The orientation determines the direction that the Animation moves in. You can change the orientation using `Animation::set_orientation()`. Some Animations (such as Cycle) don't support orientations. Animations are horizontal by default.

```c++
// Changes the orientation from horizontal to vertical
animation->set_orientation(Animation::Orientations::Vertical);
```

## Changing the Animation Timing

The _timing interval_ is the amount of time (in milliseconds) that a single cycle takes to finish. For example, an Animation with 5 cycles and an interval of 100 will take 500 milliseconds (5 * 100) to complete, while the same Animation with an interval of 500 will take 2500 milliseconds (5 * 500) to finish. You can set the Animation's timing interval via the `set_timer()` method.

You can also set a _delay interval_. The delay interval is the amount of time (in milliseconds) that the Animation waits before starting a new cycle. For example, an Animation with a speed of 500ms and a delay of 1000ms will animate for 500ms, then wait 1000ms before starting its next cycle.

**Note**: Delays only apply when fading is enabled.

### Toggling Fading

By default, Pixels fade between Animation cycles. Disabling fading causes Pixels to change instantly at the end of the cycle.

```c++
// Turns fading off
animation->set_fade(false);
```
