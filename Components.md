PixelMaestro has a hierarchy of components which are listed in order below:

1. **[Maestros](Maestros)** are the top-level component and are responsible for updating all other components. They manage the global refresh rate, brightness, event queue, and more.
	* **[Cues](Cues)** are PixelMaestro commands that have been converted into packets. These packets can be queued for later execution, saved to a file, or sent to a Maestro on another device.
	* **[Shows](Shows)** let you schedule Cues to run at a later time.
2. **[Sections](Sections)** organize multiple individual pixels into a grid, which stores the final output. Sections are the most important component since they bridge other components with the pixel grid (such as Animations and Canvases). Sections are managed by a Maestro.
	* **[Animations](Animations)** display various patterns in a Section. These patterns can be customized with various parameters such as the animation speed and orientation.
	* **[Canvases](Canvases)** let you draw custom shapes and patterns. Canvases can utilize Animations to draw shapes with changing patterns.

## Support Classes
You won't use the following components directly, but they form the core of PixelMaestro:

* **[Colors](Colors)** store individual colors as 24-bit RGB values (8 bits for red, green, and blue each). The Colors class also provides tools for generating custom colors and color palettes. Colors are used primarily in Animations and Canvases.
	* The **ColorPresets** class provides several pre-defined common colors and palettes.
* **[Pixels](Pixels)** store color values which are then sent to an output device. Pixels are controlled by Sections.
* **[Points](Points)** identify specific locations on the Pixel grid. They're also used to define the size of the grid.
* **Timings** track the update frequency for many PixelMaestro components such as the Maestro refresh rate, Animation speed, and Canvas frame rate.
* **Utilities** are common methods shared across components.
