DUKit provides a collection of functions to interact with light element discovered by the **autoDetectSlots()** function.

The following functions are provided:
* **lightCount()**
  * Get the number of lights detected by **autoDetectSlots()**
* **lightActivate(id)**
  * Turn on the light with id (id)
* **lightDeactivate(id)**
  * Turn off the light with id (id)
* **lightGetBrightness(id)**
  * Get the perceived brightness of the light with id (id)
* **lightGetRGBColor(id)**
  * Get the RGB color of the light with id (id)
* **lightGetState(id)**
  * Get the state of the light with id (id)...1=on, 0=off
* **lightSetRGBColor(id, rgb)**
  * Set the light with id (id) to the specified color (rgb)
* **lightToggle(id)**
  * Toggle the state of the light with id (id)
* **lightIterate(func)**
  * Iterate the lights discovered by the **autoDetectSlots()** function and call func with the id and light element
