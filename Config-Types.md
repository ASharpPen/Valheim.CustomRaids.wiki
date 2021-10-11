Custom Raids works off 2 different types of configuration files.

- `custom_raids.cfg`
	- General configuration includes general mod controls, overall event system changes, and debugging options.
- `custom_raids.raids.cfg`
	- Main file for adding raid configuration.
	- This file is intentionally empty.

All configurations are placed in the default BepInEx configuration folder, and generated upon starting the game.

Additionally, it is possible to add raids in separate "supplemental" files, to allow for easier separation and management.
The supplemental files must be named following the pattern:

`custom_raids.supplemental.*.cfg`

Eg.

`custom_raids.supplemental.my_custom_raids.cfg`

Furthermore, supplemental raid files can be placed in any subfolder, as long as they are in the bepinex/config folder somewhere. 