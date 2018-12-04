Maestros are the brains behind PixelMaestro. They coordinate all other components including [Sections](Sections), [Shows](Shows), and [CueControllers](Cues). Maestros also control global parameters such as the refresh rate and brightness level.

## Contents
- [Contents](#contents)
- [Creating a Maestro](#creating-a-maestro)
- [Updating the Maestro](#updating-the-maestro)
- [Changing the Refresh Rate](#changing-the-refresh-rate)
- [Interacting with Sections](#interacting-with-sections)
- [Setting a Global Brightness Level](#setting-a-global-brightness-level)
- [Creating a Show](#creating-a-show)
- [Synchronizing Components](#synchronizing-components)

## Creating a Maestro
When creating a Maestro, you need to provide at least one Section for it to manage. The following creates two Sections; one with a 10x20 Pixel grid and another with a 20x30 grid:

```c++
int num_sections = 2;
Section sections[] = {
	Section(10, 20),
	Section(20, 30)
};
Maestro maestro(sections, num_sections);
```

If you only need one Section, pass the grid dimensions directly into the Maestro's constructor. The Maestro automatically creates the new Section:
```c++
Maestro maestro(10, 20);
```

You can also use `Maestro::set_sections()` to set the Maestro's Sections.

## Updating the Maestro

The `Maestro::update()` method triggers an update of every component managed by the Maestro. The time between refreshes is determined by the Maestro's `refresh_interval`, which defaults to 50 milliseconds (20 refreshes per second). This means that every 50ms, every single component that the Maestro controls runs through its update routine. Animations and Canvases draw their next frames, Pixels calculate their current colors, etc.

**Tip:** `Maestro::update()` is non-blocking, meaning it will not prevent other tasks from running even on single-threaded devices.

When you call `Maestro::update()`, pass in the program's current runtime in milliseconds. The Maestro determines whether it should update by comparing the runtime to the last time that it updated. The Maestro then calls `Section::update()` on each of its Sections, which in turn updates all of the Section's managed components such as Animations, Canvases, and Pixels. If any of the Maestro's components have updated, the `Maestro::update()` method returns `true`.

```c++
if (maestro.update(runtime)) {
	// Run other methods here
}
```

You can bypass the runtime check and force the Maestro to update using `maestro.update(runtime, true)`. This immediately updates each component regardless of the Maestro's last update time.

## Changing the Refresh Rate

The refresh rate is the amount of time (in milliseconds) between updates. This defaults to 50ms (or 20 updates per second). You can get the refresh rate using `get_timer()` and set the refresh rate using `set_timer()`.

## Interacting with Sections

You can retrieve a Section using `get_section()`. Pass in the index of the desired Section. For more information, see the [Section documentation](Sections).

## Setting a Global Brightness Level

Use `set_brightness()` to set a global brightness level for all Sections. Global brightness changes each individual Section's brightness by calling `Section::set_brightness()`. Brightness ranges from 0 (off) to 255 (full).

## Creating a Show

Shows let you plan out actions that will execute at a later point in the Mastro's runtime. For more information, see the [Show documentation](Shows).

## Synchronizing Components

Each component under a Maestro has one or more [Timers](Timers) that tell it when to update. Although unlikely, these Timers may fall out of sync over time. You can use `Maestro::sync()` to set each Timer's last run time to the same time. This ensures that each Timer starts from the same reference point going forward.
