DUKit provides a collection of functions to interact with sign units detected by the **autoDetectSlots()** function.

The following functions are provided:
* **signCount()**
  * Get the number of signs detected by the **autoDetectSlots()** function
* * signActivate(id)**
  * Turn on the sign with id (id)
* **signDeactivate(id)**
  * Turn off the sign with id (id)
* **signClear(id)**
  * Clear the sign with id (id)
* **signSetHTML(id, html)**
  * Set the HTML of sign with id (id)
* **signSetSVG(id, svg)**
  * Set the SVG of sign with id (id)
* **signSetText(id, text)**
  * Set the text of sign with id (id)
* **signIterate(func)**
  * Iterate the sign found by the **autoDetectSlots()** function and calling the function (func) with the id and sign
