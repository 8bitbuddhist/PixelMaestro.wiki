There are three steps to running PixelMaestro:

1. Create a new [Maestro](Maestros) and define the [Sections](Sections) that it will manage. A Section is a logical arrangement of pixels in a 2D grid.
2. Configure any additional [components](Components) such as [Animations](Animations), [Canvases](Canvases), [Shows](Shows), etc.
3. Run `Maestro::update()` in a continuous loop.

The following is an Arduino sketch created using [PlatformIO](http://platformio.org/). It creates a single 10x10 grid and turns each pixel blue.

```c++
#include <Arduino.h>
#include <PixelMaestro/core/colors.h>
#include <PixelMaestro/core/maestro.h>

using namespace PixelMaestro;

/*
 * Creates a Maestro and sets a single 10x10 Section.
 * You can manage multiple Sections by passing an array of Sections in the Maestro's constructor.
 */
Maestro maestro(10, 10);

Colors::RGB blue = {0, 0, 255};

void setup () {
	Section* section = maestro.get_section(0);

	// Turns each Pixel blue
	for (unsigned char y = 0; y < section->get_dimensions()->y; y++) {
		for (unsigned char x = 0; x < section->get_dimensions()->x; x++) {
			section->set_one(x, y, &blue);
		}
	}
}

void loop() {
	// Updates the Maestro, then get each pixel's current color
	if (maestro.update(millis())) {
		for (unsigned char y = 0; y < maestro.get_section(0)->get_dimensions()->y; y++) {
			for (unsigned char x = 0; x < maestro.get_section(0)->get_dimensions()->x; x++) {
				Colors::RGB pixel_color = maestro.get_pixel_color(0, x, y);
				// Here you would add code to display each color on an output device
			}
		}
	}
}
```
