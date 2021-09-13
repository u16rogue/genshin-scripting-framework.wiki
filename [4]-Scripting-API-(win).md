# `win.find_module(module_name)`
Parses the game's LDR table list and finds the specified module.
* Parameters
    * module_name - [string] Name of the module to find.
* Return [table]
    ```
    {
        base_address,
        size
    }
    ```
    * base_address - [pointer] Contains the starting/base address of the module
    * size - [int] Size of the module
* Remarks
    * When the module is not found, this function returns a `nil`.
    * module_name parameter will still require the `.dll` postfix as this API will use exact string matches.
* Permission
    * None