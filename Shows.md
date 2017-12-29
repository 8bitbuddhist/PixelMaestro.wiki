Shows let you schedule the execution of [Cues](cue.md) at later times during the Maestro's runtime. Using a Show, you can plan out changes to the Maestro in advance and play them out over a period of time.

Shows contain [`Events`](#adding-events), which tell the Show what action to perform and when to perform it. Events are explained in detail below.

## Contents
1. [Creating a Show](#creating-a-show)
2. [Adding Events](#adding-events)
3. [Timing Methods](#timing-methods)
4. [Looping](#looping)
5. [Other Methods](#other-methods)
6. [Event List](#event-list)

## Creating a Show
To create a Show, call `Maestro::set_show()` and pass in the Events you want to run.

**Tip:** `set_show()` automatically calls `set_cue_controller()` in case you haven't already initialized a CueController.

## Adding Events
`Events` store the actions that will run and their start time. Events consist of:
* A `time` when the Event will run in relation to the program's runtime, and
* A [`Cue`](cue.md) that runs when the Event executes.

An Event is executed when its `time` is matched or exceeded by the program's runtime. When an Event runs, its `Cue` is loaded and executed. Each Show contains at least one Event. As each Event executes, the Show tracks the index of the next queued Event so that each Event runs sequentially.

You can pass the Event list in `Maestro::set_show()`. To change or reset the Event list, use `Show::set_events()`.

This example creates two Events: one that adds a new Canvas, and one that draws a circle onto the newly created Canvas. Both of these events occur 5 seconds (5000 milliseconds) into the Maestro's runtime.

```c++
#include "cue/canvascuehandler.h"
#include "cue/event.h"
#include "cue/sectioncuehandler.h"

...
// Configure Maestro and CueController
...

int num_events = 2;
Event events[num_events] = {
	Event(5000, section_handler->set_canvas(0, 0, CanvasType::ColorCanvas)),
	Event(5000, canvas_handler->draw_circle(0, 0, Colors::GREEN, 5, 5, 2, true))
}
maestro.set_show(events, num_events);
```

## Timing Methods
A Show can use one of two timing methods: relative or absolute. Relative time measures the amount of time that has passed since the last Event. For example, if Event 1 has a time of 1000 and Event 2 has a time of 2000 ms, Event 1 executes 1000 ms after the program starts, and Event 2 executes 2000 ms after Event 1.

Absolute time measures the amount of time that has passed since the program started. Using the same example above, Event 1 executes 1000 ms after the program starts, and Event 2 executes 2000 ms after the program starts (or1000 ms after Event 1 starts).

## Looping
After a Show completes its last Event, it won't do anything except update the Maestro. However, with looping enabled, the Show will repeat its Events indefinitely. To enable looping, call `Show::set_looping(boolean)`. To determine whether a Show is looping, call `Show::get_looping()`. Looping only works when using relative time.
