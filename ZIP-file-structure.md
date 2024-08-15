# Structure for the mods folder at the solder server

* Mods (folder)
	* [modslug] (folder)
		* [modslug-ver].zip
		* [modslug-ver].jar (if mod.jar)

# Structure for zipped files

* Example 1 (Regular mods):
	* [modslug-mcver-modver].zip
		* mods/ (folder inside zip)
			* [modslug-mcver-modver].jar
	* [modslug-mcver-modver].jar

* Example 2 (Configs):
	* [configpack-confver].zip
		* config/
			* configA.cfg
			* configB.cfg
		* stuff.txt
		* server.dat

* Example 3 (Forge):
	* [forge-forgever].zip
		* bin/
			* modpack.jar (Forge universal binary jar)
