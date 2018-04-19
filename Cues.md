Cues are serialized PixelMaestro commands. Using Cues, you can save a Maestro's configuration to a file, send commands to another device, or [schedule actions](Shows.md) to run at a later time.

## Contents

1. [Initializing the CueController](#initializing-the-cuecontroller)
  1. [Setting the Buffer Size](#setting-the-buffer-size)
  2. [Enabling CueHandlers](#enabling-cuehandlers)
2. [Creating Cues](#creating-cues)
3. [Running Cues](#running-cues)
4. [Header Parameters](#header-parameters)
5. [Payload Parameters](#payload-parameters)

## Initializing the CueController

All Cues pass through a `CueController`. CueControllers are responsible for assembling Cues for sending, as well as processing incoming Cues. CueControllers are managed by [Maestros](Maestros).

Start the CueController by calling `Maestro::set_cue_controller()`. Calling [`Maesto::set_show()`](https://github.com/Anewman2/PixelMaestro/wiki/Shows) also starts the CueController.

```c++
#include "core/maestro.h"
#include "cue/cuecontroller.h"
...
CueController* controller = maestro.set_cue_controller();
```

### Setting the Buffer Size

While a Cue is being created or processed, it is temporarily held in a buffer. This buffer must be large enough to hold the entire Cue or else the CueController will drop the Cue. While most Cues are relatively small (20-30 bytes), some Cues (especially Canvas and Show Cues) can be several kilobytes. By default, the buffer size is 256 bytes.

You can specify a custom buffer size when calling `maestro.set_cue_controller()` (up to `65535`). This way, you can set a small buffer for a device with little memory and a large buffer for a device with lots of memory. Omitting this defaults to a buffer size of 256 bytes, which is enough for most Cues.

```c++
uint16_t buffer_size = 65535;
CueController* controller = maestro.set_cue_controller(buffer_size);
```

### Enabling CueHandlers

The CueController itself doesn't create or run Cues. Instead, it delegates to `CueHandlers`, which map Cues to and from PixelMaestro commands. Each of the core PixelMaestro classes has an associated CueHandler responsible for mapping its methods to and from Cues.

To use a CueHandler, you have to enable it in the CueController using `CueController::enable_handler(CueController::Handler handler)`. This tells the CueController that the CueHandler is available to process any incoming Cues that match the CueHandler. For example, enabling a `SectionCueHandler` means the CueController can generate and interpret Section-related Cues. If the CueController receives a Cue but can't match it to an appropriate CueHandler, it ignores the Cue altogether.

```c++
// Creates a new SectionCueHandler
SectionCueHandler* handler = static_cast<SectionCueHandler*>(controller->enable_handler(CueController::Handler::SectionCueHandler));
```

**Tip**: To save on memory (especially on embedded devices), only enable the CueHandlers you need.

## Creating Cues

You can create a Cue by calling a method in an enabled CueHandler. The method names and parameters are the same as in the associated PixelMaestro class with the exception of the `section` and `layer` parameters. `section` is the index of the Section that you want to modify (relative to the Maestro), and `layer` is the index of the Layer you want to modify (relative to the Section). Leaving the Layer index as 0 modifies the Section itself.

**Note:** Almost all CueHandler methods require the index of the Section and Layer you want to modify. The Layer index indicates the depth of the Layer from the Section (index 0 points to the Section itself).

For example, to create a Cue that changes a Section's dimensions, enable the `SectionCueHandler` and call `SectionCueHandler::set_dimensions(section, layer, x, y)`. This generates a Cue and stores it in the CueController's buffer. This also returns a pointer to the buffer, but you can also use `CueController::get_cue()`.

The following example sets a `Layer`, then sets an `Animation` on the `Layer`. This is just an example, as you normally wouldn't generate and run a Cue on the same Maestro:

```c++
#include "cue/sectioncuehandler.h"

...
// The index of the Section (in `Maestro::sections_`).
int section_index = 0;

// How far down the Layer is.
// For example, an index of 1 affects the base Section's Layer, while an index of 2 affects the Layer's Layer.
int layer_index = 0;

// Enable CueHandlers
SectionCueHandler* section_handler = static_cast<SectionCueHandler*>(controller->enable_section_cue_handler());
AnimationCueHandler* animation_handler = static_cast<AnimationCueHandler*>(controller->enable_animation_cue_handler());

// Set the new Layer
section_handler->set_layer(section_index, layer_index, Colors::MixMode::Overlay);
controller->run();

// Create an Animation on the new Layer
layer_index += 1
section_handler->set_animation(section_index, layer_index, AnimationType::Solid);
controller->run();

// Set the Animation's Palette
animation_handler->set_palette(section_index, layer_index, &ColorPresets::Colorwheel_Palette);
controller->run();
```

## Running Cues

You can run Cues stored in the CueController buffer using `CueController::run()`. You can also run Cues using `CueController::run(unsigned char* cue)` where the Cue is passed in as the parameter. This lets you run Cues from external sources such as files.

For cases where you need to read in parts of a Cue at a time (e.g. using `Serial.read()` on an Arduino), use `CueController::read(byte)`. This reads the Cue byte-by-byte into the CueController's buffer until the Cue is completely loaded, then executes the Cue once it's done. The CueController then resets the buffer and repeats the process for the next incoming Cue. You can feed in a continuous stream of Cues and the CueController will automatically detect when one Cue ends and the next one begins.

```c++
// Setup
Serial.begin(9600);

// Loop
if (Serial.available()) {
    controller.read(Serial.read());
}
```

**The following sections are for reference only.**

## Header Parameters

Cues are byte arrays approximately 20-50 bytes long. Each Cue starts with a header containing the following:

1. **ID**: a specific set of characters marking the beginning of a Cue.
2. **Size**: the size of the Cue's payload (aka the command and its parameters).
3. **Checksum**: a value generated to confirm the integrity of the Cue. This is done by summing up the entire Cue, dividing by 256, and taking the remainder.

The ID and checksum are used as validation only when loading Cues from external sources. Cues generated in the CueController bypass this step altogether.

## Payload Parameters

Payloads vary in length depending on the command (stored in the _size_ component of the header), but each payload contains most of these parameters:

1. **Handler**: the CueHandler that generated this Cue. This tells the CueController which CueHandler should process this Cue.
2. **Action**: the method that created this Cue. CueHandlers use this to determine which PixelMaestro command to run.
3. **Type**: one of several possible options depending on the component. E.g. for Canvases, this specifies the type of Canvas. Only certain CueHandlers use this parameter.
4. **Section**: the index of the Section that this Cue modifies.
5. **Layer**: the index of the Layer that this Cue modifies in relation to its base Section (e.g. a value of _2_ points two levels down, which is the Layer's Layer).
6. **Options**: A variable-length set of options specific to each Action. Most Options are less than 10 bytes long, but some (e.g. copying color arrays or Canvas frames) can easily reach 2KB+.
