The following is an Arduino sketch running a simple Animation:
```c++
#include <Arduino.h>
#include <PixelMaestro/colorpresets.h>
#include <PixelMaestro/core/maestro.h>

using namespace PixelMaestro;

// Creates a Maestro with a single 10x10 Section
Maestro maestro(10, 10);

void setup () {
	// Sets the refresh interval to 50ms
	maestro.set_timing(50);

	// Creates a new blinking animation and sets a new Palette using the Colorwheel preset
	Animation* animation = maestro.get_section(0)->set_animation(AnimationType::Blink, ColorPresets::COLORWHEEL, 12);
	// Sets the length of each animation cycle to 500ms
	animation->set_speed(500);
}

void loop() {
	maestro.update(millis());

	for (unsigned char y = 0; y < maestro.get_section(0)->get_dimensions()->y; y++) {
		for (unsigned char x = 0; x < maestro.get_section(0)->get_dimensions()->x; x++) {
			Colors::RGB color = maestro.get_pixel_color(0, x, y);
			// Send color values to output device
		}
	}
}
```

`loop()` only updates the Maestro. You'll need to add extra code to copy values from the `color` variable to your output device.