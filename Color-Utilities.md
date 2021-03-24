DUKit provides a number of functions to generate and manipulate RGB colors.

An RGB color is a list table with value items for red, green, and blue. Each item must be an integer value from 0 to 255.

The following predefined RGB values are provided:
* **RGB_BLACK**
* **RGB_WHITE**
* **RGB_RED**
* **RGB_YELLOW**
* **RGB_GREEN**
* **RGB_CYAN**
* **RGB_BLUE**
* **RGB_MAGENTA**

The following function are available:
* **normalizeRGB(rgb)**
  * make sure that the components of the value (rgb) are integers from 0 to 255
* **calcColorAzimuth(s_rgb, t_rgb, to_radians)**
  * Calculate the azimuth (0=red, 90=blue) between the source (s_rgb) and the target (t_rgb)
* **calcColorElevation(s_rgb, t_rgb, to_radians)**
  * Calculate the elevation (0=no green, 90=full green) between the source (s_rgb) and the target (t_rgb)
* **calcColorDistance(s_rgb, t_rgb)**
  * Calculate the distance between the source (s_rgb) and the target (t_rgb)
* **calcRGBFromAED(azim, elev, dist, is_radians)**
  * Calculate an RGB value from the azimuth (0=red, 90=blue), elevation (0=no green, 90=full green), distance, and is_radians to specify whether the parameters are in radians or degrees