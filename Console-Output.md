DUKit provides a collection of functions to help filter messages printed to the console. An exported variable named **CONSOLE_LOUDNESS** can be set with a filter value that is used to filter the output based on degree of severity of the message.

**CONSOLE_LOUDNESS** can be set to one of the following levels:
* **QUIET** - suppress all output
* **ERRORS** - show only errors
* **WARNINGS** - show warnings and errors
* **DEBUG** - show all output

Functions to print to the console with these levels are:
* **err(msg, ex)**
  * print an **ERRORS** level message (msg) to the console and optionally, if true is passed via ex, raise the error and exit execution
* **warn(msg)**
  * print a **WARNINGS** level message (msg)
* **debug(msg)**
  * print a **DEBUG** level message (msg)
* **test(cond, errmsg, dbgmsg)**
  * test a condition for truth (cond) and IF false print the **ERRORS** level message (errmsg) to the console with the ex parameter set true and if provided also print the **DEBUG** level message (dbgmsg) to the console
