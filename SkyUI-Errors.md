This guide covers several topics that were not yet covered in the [Quickstart guide](MCM-Quickstart).  
For details on the referenced functions, see the [API Reference](MCM-API-Reference).

* [Error Code 1: The Skyrim Script Extender (SKSE) is not running...](#ERR_SKSE_MISSING)
* [Error Code 2: Your Skyrim Script Extender (SKSE) is outdated...](#ERR_SKSE_VERSION_RT)
* [Error Code 3: Your Skyrim Script Extender (SKSE) scripts are outdated...](#ERR_SKSE_VERSION_SCPT)
* [Error Code 4: Your Papyrus INI settings are invalid...](#ERR_INI_PAPYRUS)
* [Error Code 5: Incompatible menu file...](#ERR_SWF_INVALID)
* [Error Code 6: Menu file version mismatch...](#ERR_SWF_VERSION)

## <a id="ERR_SKSE_MISSING"></a> Script Initialization
## <a id="ERR_SKSE_VERSION_RT"></a> Script Initialization
## <a id="ERR_SKSE_VERSION_SCPT"></a> Script Initialization
## <a id="ERR_INI_PAPYRUS"></a> Script Initialization
## <a id="ERR_SWF_INVALID"></a> Script Initialization
## <a id="ERR_SWF_VERSION"></a> Script Initialization


#### OnConfigInit

------------------------------------------------------------
Problem: There's an error message telling me about a problem with the Skyrim Script Extender (SKSE).

Solution: There are two things that can cause this:
	1)	You didn't install the Skyrim Script Extender (or you installed it incorrectly).
		Get it from http://skse.silverlock.org/ and follow the included instructions.
		
	2)	Everything was fine before, then Skyrim was patched to a new version and the message started appearing.
		This is because each new patch also requires an update of SKSE. So just you'll just have to wait until that is released, then
		get the new version and everything should be back to normal.

	If you have problems installing or running SKSE, have a look at Gopher's video guide:
		http://www.youtube.com/watch?v=xTGnQIiNVqA

------------------------------------------------------------
Problem: There's an error message telling me about a problem with some incompatible menu (SWF) file.

Solution: There are several reasons this might happen.
	1)	You didn't uninstall an old version of SkyUI before upgrading to 3.0 or newer.
		See the Uninstallation section and make sure you really removed everything, and then install the new version again.

	2)	There's another mod that overrides a particular menu file SkyUI is using as well.
		If this is the case, you'll have to pick one of the two mods.

	If you want another mod to be able to override certain menu files of SkyUI while keeping the rest, you can disable these
	warning messages individually in the SkyUI configuration menu ('Advanced' page).