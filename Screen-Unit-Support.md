DUKit provides a collection of functions to interact with screen units detected by the **autoDiscoverSlots()** function.

The following functions are provided:
* **screenCount()**
  * Get the number of screens detected by the **autoDetectSlots()** function
* **screenActivate(id)**
  * Turn on the screen with id (id)
* **screenDeactivate(id)**
  * Turn off the screen with id (id)
* **screenClear(id)**
  * Clear the screen with id (id)
* **screenSetHTML(id, html)**
  * Set the HTML of screen with id (id)
* **screenSetSVG(id, svg)**
  * Set the SVG of screen with id (id)
* **screenSetText(id, text)**
  * Set the text of screen with id (id)
* **screenIterate(func)**
  * Iterate the screens found by the **autoDetectSlots()** function and calling the function (func) with the id and screen
