Callbacks are Lua functions that you can register to be called upon a specific event. To register a callback see the [gsf.register_callback]([4.1]-Scripting-API-(gsf)#gsfregister_callbackid-callback) API

* `Cancelable` - Cancelable callbacks allows you to **optionally** return a boolean value. By returning `true` the callback event is canceled and the entire event is prevented from occurring (this includes other scripts after the current instance and the original event source internally) otherwise, returning `false` will let the event continue. By not returning anything the default behavior is similar to returning `false`.

* `Returnable` - Returnable callbacks allows you to **optionally** return a value. By returning a value the callback event will use the value returned from your callback and cancel the event. By returning nothing the event will continue to be dispatched to the rest of the callbacks.

# on_animator_speed
Callback for modifying entity *animation* speed.
* ID: `on_animator_speed`
* Function signature
```lua
function on_animator_speed(animator, speed)
    return <override_speed> -- optional
end
```
* Function signature arguments
    * animator - [UnityEngine.Animator] Animator object of the entity.
    * speed - [float] The current speed of the entity.
* Return
    * override_speed - **OPTIONAL** [float] Overrides the current speed value.
* Remarks
    * **Returnable**
    * animator derives from `UnityEngine.Object`.

# on_imgui_draw
Callback used for calling ImGUI API and ImGUI rendering.
* ID: `on_imgui_draw`
* Function signature
```lua
function on_imgui_draw()

end
```
* Function signature arguments
* Remarks

# dx_draw
Callback function for `ID3D11DeviceContext::Draw`
* ID: `dx_draw`
* Function signature
```lua
function dx_draw(VertexCount, StartVertexLocation)
    return false
end
```
* Function signature arguments
    * VertexCount - [int] *See callback function*
    * StartVertexLocation - [int] *See callback function*
* Remarks
    * **Cancelable**

# dx_drawindexed
Callback function for `ID3D11DeviceContext::DrawIndexed`
* ID: `dx_drawindexed`
* Function signature
```lua
function dx_drawindexed(IndexCount, StartIndexLocation, BaseVertexLocation)
    return false
end
```
* Function signature arguments
    * IndexCount - [int] *See callback function*
    * StartIndexLocation - [int] *See callback function*
    * BaseVertexLocation - [int] *See callback function*
* Remarks
    * **Cancelable**

# on_unload
Callback used when the script is unloading.
* ID: `on_unload`
* Function signature
```lua
function on_unload()

end
```
* Function signature arguments
* Remarks

# menu_imgui_tab
Callback for drawing ImGui controls on the GSF menu within its own separate tab.
* ID: `menu_imgui_tab`
* Function signature
```lua
function menu_imgui_tab()

end
```
* Function signature arguments
* Remarks
    * GSF will use the script's configured name as a tab title.

# on_key
Callback used when a key is pressed (down) or released (up).
* ID: `on_key`
* Function signature
```lua
function on_key(is_down, key)
    return false
end
```
* Function signature arguments
    * is_down - [bool] Set to `true` if the key is pressed/held (down), otherwise `false` when releasing the key (up).
    * key - [int] The virtual key code of the key. For reference see [Virtual-Key Codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes)
* Remarks
    * **Cancelable**