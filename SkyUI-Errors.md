* [Error Code 1: The Skyrim Script Extender (SKSE) is not running...](#ERR_SKSE_MISSING)
* [Error Code 2: SKSE is outdated...](#ERR_SKSE_VERSION_RT)
* [Error Code 3: SKSE scripts are outdated...](#ERR_SKSE_VERSION_SCPT)
* [Error Code 4: Your Papyrus INI settings are invalid...](#ERR_INI_PAPYRUS)
* [Error Code 5: Incompatible menu file...](#ERR_SWF_INVALID)
* [Error Code 6: Menu file version mismatch...](#ERR_SWF_VERSION)

## <a id="ERR_SKSE_MISSING"></a> Error Code 1: The Skyrim Script Extender (SKSE) is not running...
There are two things that can cause this:

### Error source #1
You didn't install the Skyrim Script Extender (or you installed it incorrectly).
#### Solution
Get SKSE from http://skse.silverlock.org/ and follow the installation instructions included in the readme file.
If you have problems installing or running SKSE, have a look at Gopher's video guide: http://www.youtube.com/watch?v=xTGnQIiNVqA

### Error source #2
Everything was fine before, then Skyrim was patched to a new version and the message started appearing. This is because each new patch also requires an update of SKSE.

#### Solution
You'll have to wait until an SKSE update is released, then install it.


## <a id="ERR_SKSE_VERSION_RT"></a> Error Code 2: SKSE is outdated...
## <a id="ERR_SKSE_VERSION_SCPT"></a> Error Code 3: SKSE scripts are outdated...
## <a id="ERR_INI_PAPYRUS"></a> Error Code 4: Your Papyrus INI settings are invalid...
* This is caused by one, or more, of your Papyrus ini variables being out of range.
* Open `Skyrim.ini` with notepad, which is found in `My Documents/My Games/Skyrim/` and reset the following values to their respective defaults
```
[Papyrus] 
iMinMemoryPageSize=128
iMaxMemoryPageSize=512
iMaxAllocatedMemoryBytes=76800
```
You may also have to reset these values in `SkyrimCustom.ini`, if it exists, which is in the same directory.

## <a id="ERR_SWF_INVALID"></a> Error Code 5: Incompatible menu file...
* You didn't uninstall an old version of SkyUI before upgrading to 3.0 or newer.
  See the Uninstallation section and make sure you really removed everything, and then install the new version again.
* There's another mod that overrides a particular menu file SkyUI is using as well.
  If this is the case, you'll have to pick one of the two mods.

If you want another mod to be able to override certain menu files of SkyUI while keeping the rest,
you can disable these warning messages individually in the SkyUI configuration menu ('Advanced' page).
## <a id="ERR_SWF_VERSION"></a> Error Code 6: Menu file version mismatch...