Cues are serialized PixelMaestro commands. Using Cues, you can save a Maestro's configuration to a file, send commands to another device, or [schedule actions](Shows) to run at a later time.

## Contents

- [Contents](#contents)
- [Initializing the CueController](#initializing-the-cuecontroller)
  - [Setting the Buffer Size](#setting-the-buffer-size)
  - [Enabling CueHandlers](#enabling-cuehandlers)
- [Creating Cues](#creating-cues)
- [Running Cues](#running-cues)
- [Header Parameters](#header-parameters)
- [Payload Parameters](#payload-parameters)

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

To use a CueHandler, you have to enable it in the CueController using `CueController::enable_<Handler name>_cue_handler();`. This initializes the appropriate CueHandler and registers it with the CueController so that it can handle the appropriate Cues. For example, enabling a `SectionCueHandler` means the CueController can both create and receive Section-related Cues. If the CueController receives a Cue but can't match it to an appropriate CueHandler, it drops the Cue.

```c++
// Creates a new SectionCueHandler
SectionCueHandler* handler = static_cast<SectionCueHandler*>(controller->enable_section_cue_handler());
```

**Tip**: To save on memory (especially on embedded devices), only enable the CueHandlers you need.

## Creating Cues

You can create a Cue by enabling a CueHandler and calling one if its methods. CueHandler methods are identical to the methods present in the associated PixelMaestro class, with the exception of the `section` and `layer` parameters. `section` is the index of the Section that you want to modify (according to the Maestro's section array), and `layer` is the index of the Layer you want to modify relative to the Section itself. For instance, a Layer index of `1` modifies the Section's Layer, and an index of `2` modifies that Layer's Layer. Leaving the Layer index as 0 means the Cue will apply to the Section itself.

For example, let's use Cues to add a Layer onto a Section, then add an Animation to the Layer. We'll start by enabling the required CueHandlers. Note that enabling a CueHandler returns a pointer to the CueHandler instance. We'll use this to call the appropriate methods, which generates and stores a new Cue in the CueController's buffer. We then immediatley tell the CueController to run the Cue stored in the buffer before moving on to the next Cue.

**Tip:** You can get the currently buffered Cue using `CueController::get_cue()`.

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
layer_index += 1;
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

1. **ID**: a specific set of characters (`PMC`) marking the beginning of a Cue.
2. **Size**: the size of the Cue's payload (AKA the command and its parameters).
3. **Checksum**: a value generated to confirm the integrity of the Cue. This is done by summing up the entire Cue, dividing by 256, and taking the remainder.

The ID and checksum are used as validation only when loading Cues from external sources. Cues generated in the CueController bypass this step altogether.

## Payload Parameters

Payloads vary in length depending on the command, but each payload contains most of these parameters:

1. **Handler**: the CueHandler that generated this Cue. This tells the CueController which CueHandler to forward the Cue to.
2. **Action**: the method that created this Cue. CueHandlers use this to determine which component to run the Cue on (Section, Maestro, Canvas, etc.).
3. **Type**: one of several possible options depending on the component. E.g. for Canvases, this specifies the type of Canvas. Only certain CueHandlers use this parameter.
4. **Section**: the index of the Section that this Cue modifies.
5. **Layer**: the index of the Layer that this Cue modifies in relation to its base Section (e.g. a value of _2_ points two levels down, which is the Layer's Layer).
6. **Options**: A variable-length set of options specific to each Action. Most Options are less than 10 bytes long, but some (e.g. drawing a Canvas frame) can reach 10+ KB. If the payload doesn't fit in the CueController's buffer, the Cue is immediately dropped.
