This API is only a wrapper for ImGui. Documentation for each function exists in the [ImGui repo](https://github.com/ocornut/imgui).

**NOTE:** These API must be called from an [on_imgui_draw](Scripting-Callbacks#on_imgui_draw) callback.

| API             | Wraps              | Translation                                                                                         |
|:---------------:|:------------------:|:---------------------------------------------------------------------------------------------------:|
| imgui.begin     | ImGui::Begin       | `imgui.begin(text)` → `ImGui::Begin(text, nullptr, ImGuiWindowFlags_::ImGuiWindowFlags_NoCollapse)` |
| imgui.iend      | ImGui::End         |                                                                                                     |
| imgui.text      | ImGui::Text        | `imgui.text(text)` → `ImGui::Text(text)`                                                            |
| imgui.same_line | ImGui::SameLine    | `imgui.same_line()` → `ImGui::SameLine()`                                                           |
| imgui.button    | ImGui::Button      | `imgui.button(text)` → `ImGui::Button(text)`                                                        |
| imgui.separator | ImGui::Separator   |                                                                                                     |
| imgui.push_id   | ImGui::PushID(int) |                                                                                                     |
| imgui.pop_id    | ImGui::PopID       |                                                                                                     |