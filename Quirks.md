When using Total_Vulkan you'll have to use some functions when you work on it due that we can't use C++ defines in code. These functions are actually shorthands for untyped c++ code.

### Creating an empty handle
`var pointer:VkInstance = VkFuncs.null_handle();`<br>
This will nicely transform into<br>
`VkInstance* pointer = VK_NULL_HANDLE;`

### Vulkan versions
When creating a VkInstance you need to tell the API version you are going to use.<br>
`var appInfo = new VkApplicationInfo();`<br>
`appInfo.apiVersion = VkFuncs.version14();`<br>
This will use the VK_API_VERSION_1_4.<br>
For each version you have:
- VkFuncs.version10()
- VkFuncs.version11()
- VkFuncs.version12()
- VkFuncs.version13()
- VkFuncs.version14()
