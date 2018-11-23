This guide will walk you through setting up and using PixelMaestro to drive a 10x10 grid of LEDs.

## Contents

<!-- TOC START min:2 max:5 link:true update:false -->
  - [Core Concepts](#core-concepts)
    - [What's a Section?](#whats-a-section)
    - [What's a Maestro?](#whats-a-maestro)
  - [Using PixelMaestro](#using-pixelmaestro)
    - [Sample Sketch](#sample-sketch)

<!-- TOC END -->

## Core Concepts

Let's start by introducing two key components of PixelMaestro: `Sections` and `Maestros`.

### What's a Section?

A [`Section`](Sections) is a virtual 2D grid of pixels. It maintains this grid in memory as an array known as a *framebuffer*. Each pixel corresponds to an individual LED and primarily stores color values for output. `Sections` also manage other components that affect output, such as [`Canvases`](Canvases) and [`Animations`](Animations).

Each `Section` is assigned to a `Maestro`. A `Section` can only be assigned to one `Maestro`, but one `Maestro` can have multiple `Sections` assigned to it.

### What's a Maestro?

[`Maestros`](Maestros) are the brains behind PixelMaestro. They manage and coordinate all other components, particularly `Sections` and [`Shows`](Shows). They're also where you set global parameters such as the grid's maximum brightness and refresh rate. Lastly, `Maestros` provide a means to access an individual pixel's color for output to your physical hardware.

By default, Maestros update every 50 milliseconds (20 times per second) for an effective frame rate of 20 frames per second (fps). You can change this using `Maestro::set_timer(milliseconds)`;

A `Maestro` can manage multiple `Sections`. While you don't necessarily _need_ a `Maestro` to run PixelMaestro, they add a great deal of convenience and functionality.

## Using PixelMaestro

There are four steps to using PixelMaestro:

1. Initialize a new `Maestro` and define the `Section(s)` that it will manage.
2. Perform any initial configuration of the `Maestro` and `Section(s)`. This includes setting `Animations`, `Canvases`, `Shows`, etc.
3. Run the Maestro's `update()` method in a continuous loop and provide it with the program's current runtime on each loop. This refreshes the `Maestro` and all of its components.
4. Copy the contents of the `Section's` framebuffer to the output device. The exact implementation will vary depending on the type of device you're outputting to.

### Sample Sketch

Below is a sample Arduino sketch created using [PlatformIO](http://platformio.org/). It creates a `Section` representing a 10x10 grid, sets a simple blinking animation using a pre-made color scheme, then retrieves each pixel's color from the framebuffer.

**Tip:** You can pair PixelMaestro with a library like [NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) to pass colors from the `Section` to the LEDs.

```c++
#include <Arduino.h>
#include <PixelMaestro/animation/blinkanimation.h>
#include <PixelMaestro/colorpresets.h>
#include <PixelMaestro/core/colors.h>
#include <PixelMaestro/core/maestro.h>

using namespace PixelMaestro;

/*
 * Create a Maestro with a single 10x10 Section.
 * For multiple Sections, declare an array of Sections and provide the dimensions of each Section in the Section's constructor.
 * Then, pass the array in the Maestro's constructor.
 */
Maestro maestro(10, 10);

void setup () {
	Section* section = maestro.get_section(0);

	/*
	 * Create and configure a Blink Animation.
	 * The ColorPresets class provides several pre-built colors and palettes.
	 * We'll decrease the Animation's cycle time (making it blink every second) and disable fading.
	 */
	Animation* animation = section->set_animation(AnimationType::Blink);
	animation->set_palette(&ColorPresets:Rainbow_Palette);
	animation->set_timer(500);
	animation->set_fade(false);
}

void loop() {
	/*
	 * Update the Maestro. This refreshes every component including the Section and its Animation.
	 * update() is non-blocking, so you can run other actions within the loop.
	 */
	if (maestro.update(millis())) {
		// Step through the grid and retrieve each pixel's color.
		for (unsigned char y = 0; y < maestro.get_section(0)->get_dimensions()->y; y++) {
			for (unsigned char x = 0; x < maestro.get_section(0)->get_dimensions()->x; x++) {
				Colors::RGB pixel_color = maestro.get_pixel_color(0, x, y);
				// Here you would add code to send pixel_color to its corresponding LED.
			}
		}
	}
}
```
