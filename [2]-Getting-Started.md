# Prerequisite
* Windows
* [DirectX 11 SDK](https://www.microsoft.com/en-au/download/details.aspx?id=6812)
* [Visual Studio 2019](https://visualstudio.microsoft.com/) or greater
* [Git](https://git-scm.com/downloads)

# Cloning
This requires [Git](https://git-scm.com/). If you don't have Git yet you can [download it here](https://git-scm.com/downloads).

* If you are planning on contributing or want access to the repo's history locally:
    
    ```sh
    git clone https://github.com/u16rogue/genshin-scripting-framework.git
    ```

* If you only want to compile and use GSF:

    ```sh
    git clone --depth 1 --branch master https://github.com/u16rogue/genshin-scripting-framework.git
    ```

# Projects

* `gsf-client` - The client that's loaded into the game, this provides the scripting API and ability to load LUA scripts.
* `gsf-launcher` - (*optional*) Used for launching the game and loading `gsf-client` into it. Requires gsf-client to be built (This is already set up in the project as a dependency).

# Compiling
The project is ready to compile immediately, you can proceed by opening the solution file, set up the configuration (Release x64), and start building.

*If you get an error regarding a missing macro (**GIT_HASH** and **GIT_BRANCH**) and a header file (**git_info.h**), simply build the project once and it should fix the problem. The macro and header file is automatically generated pre-build.*

# Output
The built binaries are located at `build\Release_x64` for release builds and `build\Debug_x64` for debug builds.

# Implementing an autoexec lua script
An autoexec lua script is a script that automatically gets loaded and executed the moment GSF is loaded. To implement:
1. Create a header file named `autoexecdef.h` in `gsf-client`. (`gsf-client\autoexecdef.h`)
1. Define a macro named `GSF_AUTOEXEC_SCRIPT_PATH` and set the value as the **absolute** path of your designated autoexec script (`#define GSF_AUTOEXEC_SCRIPT_PATH "C:\autoexec.lua"`)

**Note:** `autoexec` scripts is limited to 2 API's which is [gsf.import]([4.1]-Scripting-API-(gsf)#gsfimportfile_path) and [gsf.load]([4.1]-Scripting-API-(gsf)#gsfloadfile_path)