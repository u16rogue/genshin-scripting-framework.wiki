# Prerequisite
* [Microsoft Visual C++ Redistributable for Visual Studio 2019](https://visualstudio.microsoft.com/downloads/#microsoft-visual-c-redistributable-for-visual-studio-2019)
* *(optional)* Bypass for mhyprot2

# Injecting
General usage of GSF is by injecting `gsf-client.dll` to `GenshinImpact.exe`. Upon successful injection a top menu bar should appear ingame where you can access GSF's features.

You can also use `gsf-launcher` to load GSF to Genshin Impact. if you are using this method make sure that the game is currently not running and to execute the launcher with administrator privilege.

**Note:** `gsf-launcher` does **NOT** disable the anti-cheat mhyprot2. GSF might load in-game but the anti-cheat is still active in the background, do also take note that both the launcher and client do not provide *evasion* against detection (if any is in place anyway).

# Showing GSF's Menu
Press <kbd>INSERT</kbd>

# Loading Lua Scripts
Lua Scripts can be loaded through the `Script Manager` window which can be accessed by opening the `Genshin Scripting Framework` dropdown on the top menu bar. Inside the `Script Manager` window you can import Lua scripts through the `Import` dropdown, upon a successful import the script should appear in the window's list where a button is provided for loading the script.

# Unloading / Shutting down GSF
You can either use the <kbd>DELETE</kbd> key or through the `Shutdown` option.