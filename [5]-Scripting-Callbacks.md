Callbacks are Lua functions that you can register to be called upon a specific event. To register a callback see the [gsf.register_callback]([4.1]-Scripting-API-(gsf)#gsfregister_callbackid-callback) API

# on_imgui_draw
Callback used for calling ImGUI API and ImGUI rendering.
* ID: `on_imgui_draw`
* Function signature
```lua
function foo()

end
```
* Function signature arguments
* Remarks

# dx_draw
Callback function for `ID3D11DeviceContext::Draw`
* ID: `dx_draw`
* Function signature
```lua
function foo(args)

end
```
* Function signature arguments
    * args - [table] Contains event and callback arguments
        * cancel - [bool] Cancels the callback preventing the call
        * VertexCount - [int] *See callback function*
        * StartVertexLocation - [int] *See callback function*
* Remarks

# dx_drawindexed
Callback function for `ID3D11DeviceContext::DrawIndexed`
* ID: `dx_drawindexed`
* Function signature
```lua
function foo(args)

end
```
* Function signature arguments
    * args - [table] Contains event and callback arguments
        * cancel - [bool] Cancels the callback preventing the call
        * IndexCount - [int] *See callback function*
        * StartIndexLocation - [int] *See callback function*
        * BaseVertexLocation - [int] *See callback function*
* Remarks

# on_unload
Callback used when the script is unloading.
* ID: `on_unload`
* Function signature
```lua
function foo()

end
```
* Function signature arguments
* Remarks

# menu_imgui_tab
Callback for drawing ImGui controls on the GSF menu within its own separate tab.
* ID: `menu_imgui_tab`
* Function signature
```lua
function foo()

end
```
* Function signature arguments
* Remarks
    * GSF will use the script's configured name as a tab title.