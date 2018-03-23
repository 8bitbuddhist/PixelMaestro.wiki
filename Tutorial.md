This guide will walk you through using PixelMaestro to drive a basic 10x10 grid of LEDs.

## Contents

<!-- TOC START min:2 max:5 link:true update:false -->
  - [Core Concepts](#core-concepts)
    - [What's a Section?](#whats-a-section)
    - [What's a Maestro?](#whats-a-maestro)
  - [How Do I Use PixelMaestro?](#how-do-i-use-pixelmaestro)
    - [Sample Sketch](#sample-sketch)

<!-- TOC END -->

## Core Concepts

First, we'll introduce the key components of PixelMaestro: `Sections` and `Maestros`.

### What's a Section?

A [`Section`](Sections) is arguably the most important component, since it directly affects the output of the LED grid. `Sections` create a virtual copy of the grid in memory (called a _framebuffer_), allowing various components to interact with it before sending its output to the actual hardware. `Sections` act as a bridge for other components that directly modify LED colors (such as [`Canvases`](Canvases) and [`Animations`](Animations)) and also let you directly get and set colors for individual LEDs.

`Sections` are assigned to `Maestros`. While one `Maestro` can manage multiple `Sections`, a `Section` can only be managed by one `Maestro`. This means you can coordinate multiple different LED grids using a single Maestro.

### What's a Maestro?

[`Maestros`](Maestros) are the brains of PixelMaestro. They're responsible for controlling and coordinating all other components, especially for timing purposes. They're also where you can set global parameters such as the brightness level and refresh rate of all Sections. [`Shows`](Shows) and [`Cues`](Cues) are also managed through `Maestros`.

While you don't necessarily _need_ a `Maestro` to run PixelMaestro, you'll miss out on a lot of functionality if you don't create one.

## How Do I Use PixelMaestro?

The setup process has four steps:

1. Create a new `Maestro` and define the `Section(s)` that it will manage.
2. Perform any initial configuration of the `Maestro` and `Section(s)`. This includes setting `Animations`, `Canvases`, `Shows`, etc.
3. Run the Maestro's `update()` method in a continuous loop and provide it with the program's runtime. This ensures the `Maestro` and its components are constantly updated.
4. Copy the contents of the `Section's` framebuffer to the output device. The exact implementation depends on the type of device you're trying to output to.

### Sample Sketch

Below is a sample Arduino sketch created using [PlatformIO](http://platformio.org/). It creates a `Section` representing a 10x10 grid, sets a basic blinking animation, then retrieves each pixel's color from the framebuffer.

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
	 Animation* animation = section->set_animation(AnimationType::Blink, &ColorPresets:Rainbow_Palette);
	 animation->set_timer(500);
	 animation->set_fade(false);
}

void loop() {
	/*
	 * Update the Maestro. This refreshes every component including the Section and its Animation.
	 * update() is non-blocking, so you can add other actions and they will continue running.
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
