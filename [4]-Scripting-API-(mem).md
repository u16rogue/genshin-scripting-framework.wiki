# `mem.ida_scan(start_adr, size, ida_pattern)`
Scans the memory starting at `start_adr` up until the max limit defined by the `size` parameter for a pattern provided in an IDA signature style.
* Parameters
    * start_adr - [pointer] Starting address of the scan.
    * size - [integer] Size limit of the scan from the starting address
    * ida_pattern - [string] IDA signature style pattern used for the scan
* Return
    * address - [pointer] Address of where the first occurence of the pattern was found.
* Remarks
    * This function returns `nil` if there are no matches for the given signature.
* Permission
    * None

# `mem.patch(addr, byte_array)`
Patches the memory specified by `addr` with the array of bytes provided from `byte_array`.
* Parameters
    * addr - [pointer] Address in memory as to where the `byte_array` is written.
    * byte_array - [byte array] Array of bytes to be written at the specified address.
* Return
    * 0 - Successful
    * 1 - Already patched
    * 2 - Failed to change protection to `PAGE_EXECUTE_READWRITE`
    * 3 - Failed to restore original protection
* Remarks
* Permission
    * None

# `mem.read_uint(addr, prim_t_size)`
Reads the specified memory address as an unisgned integer with a specified size.
* Parameters
    * addr - [pointer] Address in memory to read from.
    * prim_t_size - [integer] Size of the primitive int type to read
        * 1 - BYTE
        * 2 - U16
        * 4 - U32
        * 8 - U64
        * 8 - Pointer
* Return
    * value - [integer] value that was read from the target address
* Remarks
* Permission
    * None

# `mem.write_uint(addr, prim_t_size, value)`
Writes the `value` to a specified memory address
* Parameters
    * addr - [pointer] Address in memory to write.
    * prim_t_size - [integer] Size of the primitive int type to write
        * 1 - BYTE
        * 2 - U16
        * 4 - U32
        * 8 - U64
        * 8 - Pointer
    * value - [integer] Value to write
* Return
* Remarks
* Permission
    * None

# `mem.calc_rel_address_32(inst_addr, inst_size)`
Calculates the 4 byte operand relative address of the instruction to its absolute address.
* Parameters
    * inst_addr - [pointer] Address of the instruction.
    * inst_size - [integer] Size of the instruction.
* Return
    * absolute_address - [pointer] The resulting absolute address.
* Remarks
* Permission
    * None