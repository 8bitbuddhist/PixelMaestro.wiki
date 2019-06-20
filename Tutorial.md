
# Tutorial

This tutorial will show you how to use PixelMaestro to animate a 10x10 grid of LEDs.

## Contents

- [Tutorial](#Tutorial)
	- [Contents](#Contents)
	- [Core Concepts](#Core-Concepts)
		- [What's a Section?](#Whats-a-Section)
		- [What's a Maestro?](#Whats-a-Maestro)
	- [Using PixelMaestro](#Using-PixelMaestro)
		- [Sample Sketch](#Sample-Sketch)
	- [Other Topics](#Other-Topics)
		- [Changing a Pixel's color](#Changing-a-Pixels-color)
		- [Controlling LEDs directly over the wire](#Controlling-LEDs-directly-over-the-wire)
		- [Poor Performance / Running Out of Memory / Pixels Aren't Refreshing](#Poor-Performance--Running-Out-of-Memory--Pixels-Arent-Refreshing)

## Core Concepts

Let's start with the two most important components: `Sections` and `Maestros`.

### What's a Section?

A [`Section`](Sections) is a 2D representation of a pixel grid stored entirely in RAM. Each pixel corresponds to an individual LED and stores the LED's current color. This virtual grid is known as a *framebuffer*, and `Sections` act as gateways between you, other components, and the framebuffer.

`Sections` are also responsible for managing components that interact with the framebuffer, such as [`Animations`](Animations) and [`Canvases`](Canvases).

### What's a Maestro?

A [`Maestro`](Maestros) manages all other PixelMaestro components, particularly `Sections` and [`Shows`](Shows). They also store global parameters (such as the refresh rate). `Maestros` are essential for timing: they ensure that all components are continuously kept up-to-date and synchronized. For this reason, you should only create a single `Maestro` when using PixelMaestro.

Most important, a `Maestro` directly manages `Sections`. A `Maestro` can manage one or more `Sections`, but a `Section` can only be assigned to one `Maestro`.

## Using PixelMaestro

There are four steps to using PixelMaestro in your app:

1. Initialize a new `Maestro` object and any `Sections` that it will manage.
2. Configure the `Maestro` and `Section(s)`. This might include adding `Animations`, drawing `Canvases`, enabling `Shows`, etc.
3. Run the Maestro's `update()` method in a continuous loop and provide it with the application's current runtime in milliseconds.
4. Copy the contents of the `Section's` framebuffer to the output device. The exact implementation will vary depending on the type of device you're outputting to.

### Sample Sketch

Below is a sample Arduino sketch created using [PlatformIO](http://platformio.org/). It creates a `Section` containing a 10x10 grid and starts a blinking animation using a pre-defined color palette.

```c++
#include <Arduino.h>
#include <PixelMaestro/animation/blinkanimation.h>
#include <PixelMaestro/colorpresets.h>
#include <PixelMaestro/core/colors.h>
#include <PixelMaestro/core/maestro.h>

using namespace PixelMaestro;

/*
 * Create a Maestro with a single 10x10 Section.
 */
Maestro maestro(10, 10, 1);

void setup () {
	Section* section = maestro.get_section(0);

	/*
	 * Create and configure a Blink Animation.
	 * The ColorPresets class provides several pre-built colors and palettes.
	 * We'll decrease the Animation's cycle time (making it blink every second) and disable fading.
	 */
	Animation& animation = section->set_animation(AnimationType::Blink);
	animation.set_palette(ColorPresets:Rainbow_Palette);
	animation.set_timer(500);
	animation.set_fade(false);
}

void loop() {
	/*
	 * Update the Maestro. This refreshes every component including the Section and its Animation.
	 * update() is non-blocking, so you can run other actions in the loop.
	 */
	if (maestro.update(millis())) {
		// Step through the grid and retrieve each pixel's color.
		for (unsigned char y = 0; y < maestro.get_section(0)->get_dimensions().y; y++) {
			for (unsigned char x = 0; x < maestro.get_section(0)->get_dimensions().x; x++) {
				Colors::RGB pixel_color = maestro.get_pixel_color(0, x, y);
				// Here you would add code to send pixel_color to the corresponding LED.
			}
		}
	}
}
```

## Other Topics

### Changing a Pixel's color

The easiest way to set a Pixel's color without using an Animation is to use a [Canvas](Canvases) and [draw on the Pixel](Canvases#points). You can also use [`Section::set_pixel_color()`](Sections#setting-a-pixels-color), although this is a bit more complicated. See [How Pixels Work](Pixels#how-pixels-work) to learn more.

### Controlling LEDs directly over the wire

PixelMaestro can't control LEDs directly, but you can pair it with a library like [NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) or [LightWS2812](https://github.com/cpldcpu/light_ws2812). On each loop, grab the  color value of each `Pixel`  using `maestro.get_pixel_color(section_id, x_coordinate, y_coordinate)` and pass it to the library.

### Poor Performance / Running Out of Memory / Pixels Aren't Refreshing

Performance is affected by:

- How much RAM your device has and how fast its CPU is
- The number of [`Pixels`](Pixels) being rendered
- How many [`Layers`](Sections#using-layers) you have active
- Whether you're using `Animations` or `Canvases`
- Whether you're using [`Cues`](Cues)
- Any other libraries you are using simultaneously

For devices like Arduinos, your biggest limitation is memory. Each Pixel requires at least 3 bytes of RAM: one for each color channel. If fading is enabled (true by default), each Pixel will require 3 additional bytes to store its target color. If accurate fading is enabled (false by default), each Pixel will require another 3 bytes. This means that a 10x10 grid needs anywhere between 300 and 900 bytes just to store color data. You can reduce memory usage by tweaking [Pixel performance options](Pixels#performance-options).

Adding a `Layer` doubles this amount, since it creates an entirely new framebuffer with the same dimensions as the base `Section`. Adding an `Animation` or `Canvas` adds an additional byte per `Pixel` to track each Pixel's `Palette` color. If you think you're hitting your device's memory limit, try using a library like [MemoryFree](https://github.com/McNeight/MemoryFree) to monitor memory usage.

While PixelMaestro is non-blocking, it will require more CPU time as the number of Pixels and effects increases.
