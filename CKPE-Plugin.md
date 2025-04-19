[<< Back](https://github.com/Perchik71/Creation-Kit-Platform-Extended/wiki)  

> [!NOTE] 
> You should understand that the **Plugin API** may become obsolete with each new version (unrelated to the build version). Also, with the advent of the new version of **CK**, it requires its indication in the lists, if you notice that the **Plugin API** is not relevant, write it in the [issues](https://github.com/Perchik71/Creation-Kit-Platform-Extended/issues) page.

**CKPE** supports plugins. You can create your own project in **C/C++**, but it is best to study or use a ready-made project [MyFirstPlugin](https://github.com/Perchik71/Creation-Kit-Platform-Extended/tree/master/Plug-ins/MyFirstPlugin).  
When creating your project, you must include the [VoltekLib.MemoryManager](https://github.com/Perchik71/Creation-Kit-Platform-Extended/blob/master/Plug-ins/MyFirstPlugin/CKPE/Lib/VoltekLib.MemoryManager.lib) library, since the manager is used everywhere in the **CKPE API**. You can also use the assets of [MyFirstPlugin](https://github.com/Perchik71/Creation-Kit-Platform-Extended/tree/master/Plug-ins/MyFirstPlugin) project, some platform classes are passed with their interfaces without implementation, so that they can be used inside the plugin, while you will not necessarily need to open the code to the public. But you cannot use **CKPE** assets, in which case you must disclose the code and indicate authorship. And also you can't re-license, only **GPLv3**.

> [!IMPORTANT] 
> You are required to have knowledge of **С/C++**, **ASM x64**, **RE** _(Reverse Engineering)_. It makes no sense to start if you don't have these skills, or you can try to learn new things. As a debugger, **perchik71** use [x64dbg](https://github.com/x64dbg/x64dbg) tool.

# Starting

Create a project dynamic library `.dll` in **MS Visual Studio 2019** or newer, copy the [CKPE](https://github.com/Perchik71/Creation-Kit-Platform-Extended/tree/master/Plug-ins/MyFirstPlugin/CKPE) folder from the project [MyFirstPlugin](https://github.com/Perchik71/Creation-Kit-Platform-Extended/tree/master/Plug-ins/MyFirstPlugin) in the project folder. Setting the path of inclusion in the project for libraries `.\CKPE\Lib;%(AdditionalLibraryDirectories)` and for includes as `.\CKPE;$(IncludePath)`. As a forced inclusion for all project files `Common.h;%(ForcedIncludeFiles)` and specify libraries `VoltekLib.MemoryManager.lib;Shlwapi.lib;%(AdditionalDependencies)` where `Shlwapi.lib` is the standard **Shell API**.  
You should be use [runtime library](https://learn.microsoft.com/en-us/cpp/build/reference/md-mt-ld-use-run-time-library?view=msvc-170) `\MT` and multibytes codepage (no unicode).  
  
# Implementation

At the beginning `dllmain.cpp` write the following:  
``` cpp
#include "PluginAPI.h"

using namespace CreationKitPlatformExtended;
using namespace CreationKitPlatformExtended::PluginAPI;
```

You need to create several global variables about your plugin:
> [!IMPORTANT] 
> At the beginning of any plugin there should be `CKPEPlugin_`, If the name is occupied, the plugin will be skipped.

``` cpp
static const char szPluginName[] = "CKPEPlugin_NewTEST"; // <-- "NewTEST" you should replace it with your own unique one.
// The version of the plugin in the form of a string, is needed to display in the log.
static const char szPluginVersion[] = "0.1";
// The full path to this dll.
static char szPluginDllFileName[MAX_PATH];
```

You can get the path to yours .dll is in the most main function, however, you cannot use the CKPE interfaces at this stage, as you have not received them yet.
``` cpp
BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved)
{
    if (ul_reason_for_call == DLL_PROCESS_ATTACH)
    {
        // Getting the file name of this dll
        GetModuleFileNameA(hModule, szPluginDllFileName, MAX_PATH);

        // Here, your code, if you need it here...
    }
    
    return TRUE;
}
```

Below is a list of required export functions.
``` cpp
bool __stdcall CKPEPlugin_HasCanRuntimeDisabled();
bool __stdcall CKPEPlugin_GetName(char* szBuffer, uint32_t u32Size);
bool __stdcall CKPEPlugin_HasDependencies();
void __stdcall CKPEPlugin_GetDependencies(CreationKitPlatformExtended::Array<CreationKitPlatformExtended::String>* DependList);
bool __stdcall CKPEPlugin_GetVersion(char* szBuffer, uint32_t u32Size);
bool __stdcall CKPEPlugin_Query(CreationKitPlatformExtended::Core::EDITOR_EXECUTABLE_TYPE eEditorCurrentVersion,
	const char* lpcstrPlatformRuntimeVersion);
bool __stdcall CKPEPlugin_Init(void* lpData);
bool __stdcall CKPEPlugin_Shutdown(void* lpData);
```

## CKPEPlugin_HasCanRuntimeDisabled()
At the moment, the platform is not supported, it is left for the future if a user interface is implemented for this.  
This may not be implemented at all, as it requires restoring modified sections of the code to the original ones, which is not always possible to safely perform.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_HasCanRuntimeDisabled()
{
    return false;
}
```

## CKPEPlugin_GetName()
This function is called by **CKPE** whenever need to know the name of your plugin.
> [!CAUTION]
> You must copy the provided **CKPE** to the buffer, otherwise it will not work.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_GetName(char* szBuffer, uint32_t u32Size)
{
    // Copying a string to the CKPE buffer
    return !strncpy_s(szBuffer, u32Size, szPluginName, ARRAYSIZE(szPluginName));
}
```

## CKPEPlugin_HasCanRuntimeDisabled()
At the moment, the platform is not supported, it is left for the future if a user interface is implemented for this.  
This may not be implemented at all, as it requires restoring modified sections of the code to the original ones, which is not always possible to safely perform.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_HasCanRuntimeDisabled()
{
    return false;
}
```

## CKPEPlugin_HasCanRuntimeDisabled()
At the moment, the platform is not supported, it is left for the future if a user interface is implemented for this.  
This may not be implemented at all, as it requires restoring modified sections of the code to the original ones, which is not always possible to safely perform.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_HasCanRuntimeDisabled()
{
    return false;
}
```

## CKPEPlugin_HasCanRuntimeDisabled()
At the moment, the platform is not supported, it is left for the future if a user interface is implemented for this.  
This may not be implemented at all, as it requires restoring modified sections of the code to the original ones, which is not always possible to safely perform.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_HasCanRuntimeDisabled()
{
    return false;
}
```