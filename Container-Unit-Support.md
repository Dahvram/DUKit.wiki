DUKit contains a collection of functions to interact with containers that are connected to the programming board and are discovered by the **autoDetectSlots()** function.

The following functions only function accurately if the containers each contain only a single type of element:
* **containerCount()**
  * Get the number of containers found by **autoDetectSlots()**
* **containerGetItemsMass(id)**
  * Get the mass of the items in the container with the id (id)
* **containerGetItemsVolume(id)**
  * Get the volume of the items in the container with the id (id)
* **containerGetMaxVolume(id)**
  * Get the maximum volume of the container with the id (id)
* **containerGetSelfMass(id)**
  * Get the mass of the container with the id (id) excluding the mass of its contents if any
* **containerIterate(func)**
  * Iterate the containers found by **autoDetectSlots()**
