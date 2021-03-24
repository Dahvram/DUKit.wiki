DUKit has a collection of functions to interact with door units that are discovered by the call to **autoDetectSlots()**.

The following functions can be used with doors:
* **doorCount()**
  * Count the number of doors discovered by the **autoDetectSlots()** function
* **doorClose(id)**
  * Close the door with the id (id)
* **doorOpen(id)**
  * Open the door with the id (id)
* **doorGetState(id)**
  * Get the state of the door with (id)...1=open, 0=closed
* **doorToggle(id)**
  * Toggle the state of the door with id (id)
* **doorIterate(func)**
  * Iterate all of the doors that were discovered by the **autoDetectSlots()** and calling the function (func) for each id, door pair
