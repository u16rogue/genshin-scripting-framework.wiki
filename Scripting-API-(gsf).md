# `gsf.import(file_path)`
Import a script to GSF
* Parameters
    * file_path - [string] File path to the lua script to import
* Return
    * result - [bool] Returns true if the operation was successful, otherwise false.
* Remarks
    * This API is only available to the designated autoexec lua script
* Permission
    * None

# `gsf.load(file_path)`
Import and load a script to GSF
* Parameters
    * file_path - [string] File path to the lua script to import and load
* Return
    * result - [bool] Returns true if the operation was successful, otherwise false.
* Remarks
    * This API is only available to the designated autoexec lua script
* Permission
    * None

# `gsf.log(str_msg)`
Used for logging messages into the script's internal script log and if GSF is in debug mode, to the debug console.
* Parameters
    * str_msg - [string] Message to be logged
* Return
* Remarks
* Permission
    * None

# `gsf.register_callback(id, callback)`
Registers a lua callback function to be called based off the provided ID.
* Parameters
    * id - [string] ID of the callback to register for.
    * callback - [function] Lua function to be called for the event id.
* Return
    * result - [boolean] Returns **true** if the callback was successfuly registered, otherwise **false**.
* Remarks
    * Check the [Callbacks](Scripting-Callbacks) section for more information regarding function signatures and ID's
* Permission
    * None