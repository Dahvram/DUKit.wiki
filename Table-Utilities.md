DUKit provides a number of functions to help interact with tables.

The only collection type currently provided by lua is a table. Depending on how items are added to the table, it can behave as a list or array, or as a map.

If items are always appended to the table or assigned to the table with a numeric index then the table will behave as a list. However, as soon as you assign a value to the table with a key of type string, the table becomes a map and begins to behave differently.

The following functions are provided to help use and manipulate tables:
* **tableCount(tbl)**
  * Get the number of items in the table (tbl)
* **tableAppendItem(tbl, itm)**
  * Append an item (itm) to the table (tbl)
* **tableAddItem(tbl, key, itm)**
  * Add an item (itm) to the table (tbl) with the specified key (key)
* **tableInsertItem(tbl, idx, itm)**
  * Insert an item (itm) at the specified index (idx) to the table (tbl)
* **tableFindItemKey(tbl, itm)**
  * Find the key/index of the item (itm) in the table (tbl)
* **tableRemoveItem(tbl, itm)**
  * Remove the first occurrence of item (itm) in the table (tbl)
* **tableRemoveItemAt(tbl, key)**
  * Remove the item with the key (key) from the table (tbl)
* **tableItemAt(tbl, key, default)**
  * Get the item at the key (key) from the table (tbl) returning default (default) if the key is not found
* **tableIterate(tbl, func)**
  * Iterate the table (tbl) calling the function (func) with each key, value pair
* **tableShow(tbl, indent_str)**
  * Show the table (tbl) in the console using the ident string (indent_str)
* **tableType(tbl)**
  * Determine the type of the (tbl)...either "list" or "map"
* **tableToJsonString(tbl)**
  * Generate a JSON string from the table (tbl)
* **jsonStringToTable(jsn)**
  * Convert a JSON string (jsn) to a table
