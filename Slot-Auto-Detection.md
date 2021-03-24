DUKit provides a function to scan for elements attached to the slots of a programming board.

Calling the function **autoDetectSlots()** scans the unit for attached elements. If the **CONSOLE_LOUDNESS** variable of the console output functions is set to DEBUG the discovered elements and their IDs will be printed to the console.

In addition, once the **autoDetectSlots()** function is called, the discovered elements can be used via the respective element functions of DUKit.

There is only the one function:
* **autoDetectSlots()**
  * scans the programming board for attached elements
