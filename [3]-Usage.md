# Prerequisite
* [Microsoft Visual C++ Redistributable for Visual Studio 2019](https://visualstudio.microsoft.com/downloads/#microsoft-visual-c-redistributable-for-visual-studio-2019)
* *(optional)* Bypass for mhyprot2

# Injecting
General usage of GSF is by injecting `gsf-client.dll` to `GenshinImpact.exe`.

You can also use `gsf-launcher` to load GSF to Genshin Impact. if you are using this method make sure that the game is currently not running and to execute the launcher with administrator privilege.

**Note:** `gsf-launcher` does **NOT** disable the anti-cheat mhyprot2. GSF might load in-game but the anti-cheat is still active in the background, do also take note that both the launcher and client do not provide *evasion* against detection (if any is in place anyway).

# Showing GSF's Menu
Press <kbd>INSERT</kbd>

# Loading Lua Scripts
Lua Scripts can be loaded through the Scripts tab which can be accessed by opening the menu. You can import Lua scripts through the `Import Script` button.

# Unloading / Shutting down GSF
You can either use the <kbd>DELETE</kbd> key or through the `Shutdown` option.

# Open Broadcast Software Game Capture (OBS)
By default, GSF renders past OBS causing elements of GSF to not appear in OBS. (More commonly referred to as Anti-OBS).

**KNOWN ISSUES:** When enabling the option to record third party plugins (in OBS), this causes instability and may cause a crash. If you want to record with OBS and have GSF in it prefer using screen/window capture instead.
![](https://raw.githubusercontent.com/wiki/u16rogue/genshin-scripting-framework/obs.png)