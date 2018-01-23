PixelMaestro has a hierarchy of components which are listed in order below:

1. **[Maestros](Maestros)** are the top-level component and are responsible for managing all other components. They handle the global refresh rate, brightness, event queue, and more.
	* **[Cues](Cues)** are serialized PixelMaestro commands. Cues can be queued for later execution via a Show, saved to a file, or sent to run on a Maestro on another device.
	* **[Shows](Shows)** let you schedule Cues to run at a later time.
2. **[Sections](Sections)** manage individual pixels as a logical grid, which stores the final output. Sections bridge other components with the pixel grid (such as Animations and Canvases).
	* **[Animations](Animations)** display various patterns on a Section. These patterns can be customized with additional parameters such as speed and orientation.
	* **[Canvases](Canvases)** let you draw custom shapes, patterns, and even animated images.

## Support Classes

* **[Colors](Colors)** store individual colors as 24-bit RGB values (8 bits for red, green, and blue each). The Colors class also provides tools for generating custom colors and color palettes. Colors are used primarily in Animations and Canvases.
	* The **ColorPresets** class provides several pre-defined common colors and palettes.
* **[Pixels](Pixels)** store color values which are then sent to an output device. Pixels are controlled by Sections.
* **[Points](Points)** identify specific locations on the Pixel grid. They're also used to define the size of a grid.
* **Timings** track the timing of many PixelMaestro components such as the Maestro refresh rate, Animation speed, and Canvas frame rate. They tell each component when to update.
* **Utilities** are common methods shared across components.
