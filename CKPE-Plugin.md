[<< Back](https://github.com/Perchik71/Creation-Kit-Platform-Extended/wiki)  

> [!NOTE] 
> You should understand that the **Plugin API** may become obsolete with each new version (unrelated to the build version). Also, with the advent of the new version of **CK**, it requires its indication in the lists, if you notice that the **Plugin API** is not relevant, write it in the [issues](https://github.com/Perchik71/Creation-Kit-Platform-Extended/issues) page.

> [!NOTE]
> All plugins must be in the folder: *`<GAMEDIR>\CKPEPlugins\`*.
> Your debug log is there too.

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

You can get the path to yours .dll is in the most main function, however, you cannot use the **CKPE** interfaces at this stage, as you have not received them yet.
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

## CKPEPlugin_HasDependencies()
Does your plugin have dependencies on other patches implemented by **CKPE**?
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_HasDependencies()
{
    return false;
}
```

## CKPEPlugin_GetDependencies()
This function is called if the `CKPEPlugin_HasDependencies()` function has returned `true`. You need to specify the exact names of the patches, you can find them in `CreationKitPlatformExtended.log`. This file is created every time **CKPE** is launched.
> [!CAUTION]
> `Array<>` and `String` built-in **CKPE** classes, based on `std::vector<>` and `std::basic_string<>`, but with `std::allocator` is used from **CKPE**, if you have not link `VoltekLib.MemoryManager.lib` library, it will result in an error.
``` cpp
__declspec(dllexport)  
void __stdcall CKPEPlugin_GetDependencies(Array<String>* DependList)
{
    // For example:
    //*DependList = { "Console" };
}
```

## CKPEPlugin_GetVersion()
This function is called by **CKPE** whenever need to know the version of your plugin.
> [!CAUTION]
> You must copy the provided **CKPE** to the buffer, otherwise it will not work.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_GetVersion(char* szBuffer, uint32_t u32Size)
{
    // Copying a string to the CKPE buffer
    return !strncpy_s(szBuffer, u32Size, szPluginVersion, ARRAYSIZE(szPluginVersion));
}
```

## CKPEPlugin_Query()
If your plugin has satisfied some conditions **CKPE**, it wants to make sure which version of **CK** and **CKPE** your plugin is intended for.
> [!TIP]
> `lpcstrPlatformRuntimeVersion` contain the version in format: `%u.%u.%u.%u`. Example: `0.5.0.203`. If you are using **CKPE** assets, it is important for you to check it. You also can use the `CheckRuntimePlatformVersion()` function.

> [!CAUTION]
> Unlike **CKPE** patches, you must specify exactly the version or version range supported by your plugin, and this applies to the game.

> [!TIP]
> You also can use the functions: `IsEditorFallout4()`, `IsEditorSkyrimSpecialEdition()`, `IsEditorStarfield()`.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_Query(EDITOR_EXECUTABLE_TYPE eEditorCurrentVersion, const char* lpcstrPlatformRuntimeVersion)
{
    // This plugin supports skyrim editor 1.6.1130.
    return eEditorCurrentVersion == EDITOR_EXECUTABLE_TYPE::EDITOR_SKYRIM_SE_1_6_1130;
}
```

## CKPEPlugin_Init()
**CKPE** gives you its approval through this function, you can change the code, and you are provided with the **CKPE** interface.  
> [!CAUTION]
> You should compare your version of the version **Plugin API** with **CKPE**. This will help you understand which interfaces are available to you. It is your plugin that should say `no`, give an error. It is not necessary to kill the process, **CKPE** will continue to work without your plugin.

> [!CAUTION]
> `Data->Log->Instance = Data->Log` it is also mandatory that the `_MESSAGE()`, `_ERROR()` and etc functions work.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_Init(void* lpData)
{
    // This introduction is mandatory, it is more important here what is useful to use.
    auto Data = (CKPEPlugin_StructData*)lpData;
    
    // Checking the API version
    if (Data->Version != PLUGINAPI_CURRENT_VERSION)
    {
        char* szMessage = new char[1024];
        sprintf_s(szMessage, 1024,
            "FileName: %s\n"
            "This plugin \"%s\" ver. \"%s\" was built in an excellent version of the API plugin.\n"
            "The plugin cannot be started.\n"
            "Cancel the plugin launch and continue working without it?",
            PathFindFileNameA(szPluginDllFileName), szPluginName, szPluginVersion);

        if (MessageBoxA(0, szMessage, "Error", MB_YESNO | MB_ICONERROR) == IDNO)
            TerminateProcess(GetCurrentProcess(), 1);
       
        delete[] szMessage;
        return false;
    }

    // This is necessary for a number of functions _ERROR, _MESSAGE, etc.
    Data->Log->Instance = Data->Log;
    // Calling a custom main function
    return CKPEPlugin_Main(Data);
}
```

## CKPEPlugin_Shutdown()
At the moment, the platform is not supported, it is left for the future if a user interface is implemented for this.  
This may not be implemented at all, as it requires restoring modified sections of the code to the original ones, which is not always possible to safely perform.
``` cpp
__declspec(dllexport)  
bool __stdcall CKPEPlugin_Shutdown(void* lpData)
{
    return false;
}
```

## CKPEPlugin_Main()
The function, which is declared separately and called via `CKPEPlugin_Init()`, is an internal solution for the plugin, you are free to write as you like.  
It is in it that you can write everything you need.
``` cpp
bool __stdcall CKPEPlugin_Main(CKPEPlugin_StructData* Data)
{
    // nope
    return true;
}
```

# Create Menu

> [!NOTE] 
> You cannot create a menu for a plugin in **Starfield**. The platform does not support this.

Add this to the function where you got the **CKPE** context. For example this article `CKPEPlugin_Main()`.
``` cpp
// Create menu plugin
if (!CKPEPlugin_CreateSubMenu(Data))
    _ERROR("The platform's reserve has been completely used up. And you can't create a menu anymore.");
```

The function itself, you shouldn't have any problems with `CKPEPlugin_MenuItemHandler()`, it's just a handler for the user's message.
``` cpp
bool __stdcall CKPEPlugin_CreateSubMenu(CKPEPlugin_StructData* Data)
{
    if (Data->MenuYourEndId == Data->MenuYourStartId)
        // The platform's reserve has been completely used up
        return false;

    ////////////////////////////////////
    // Creating a menu for this plugin
    ////////////////////////////////////

    // The name of the menu item itself.
    strcpy_s(Data->szSubMenuName, "My First Plugin");

    // Plug-in have only 5 free indexes (reserved)
    auto Menu = CreateMenu();
    _ASSERTMSG(Menu, "Failed to create plug-in submenu");
    
    // You should only use "AppendMenuItem" or "AppendMenuSeperator" function to create a menu with a function binding.
    // It is technically connected to communicate with the platform.

    // The platform and CK itself is an ANSI project, so unicode should not be used.

    _ASSERT(AppendMenuItem(Menu, Data->MenuYourStartId + 0, "Menu Item 1", CKPEPlugin_MenuItemHandler));
    _ASSERT(AppendMenuItem(Menu, Data->MenuYourStartId + 1, "Menu Item 2", CKPEPlugin_MenuItemHandler));
    _ASSERT(AppendMenuSeperator(Menu, Data->MenuYourStartId + 2));     // Yes, the separator also has its own id, 
                                                                       // otherwise it will not be drawn
    _ASSERT(AppendMenuItem(Menu, Data->MenuYourStartId + 3, "Menu Item 3", CKPEPlugin_MenuItemHandler));
    _ASSERT(AppendMenuItem(Menu, Data->MenuYourStartId + 4, "Menu Item 4", CKPEPlugin_MenuItemHandler));

    // Send menu for CKPE
    *Data->SubMenu = Menu;

    return true;
}
```

# CKPE Interfaces

## MemoryManager
The memory manager itself, if you need to allocate memory.
### MemAlloc()
``` cpp
virtual void* MemAlloc(size_t size, size_t alignment = 0, bool aligned = false, bool zeroed = false);
```
Allocates memory of the required size in bytes, can be aligned according to alignment, and zeroed in advance.
### MemFree()
``` cpp
virtual void MemFree(void* block);
```
Release the allocated memory.
### MemSize()
``` cpp
virtual size_t MemSize(void* block);
```
Returns the size of the allocated memory for the pointer.
## Relocator
The class for changing the code.
### Rav2Off()
``` cpp
virtual uintptr_t Rav2Off(uintptr_t rav) const;
```
Return a valid address in memory by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address).
### Patch()
``` cpp
virtual void Patch(uintptr_t rav, uint8_t * bytes, uint32_t size) const;
virtual void Patch(uintptr_t rav, std::initializer_list<uint8_t> data) const;
```
Replace the specified memory area with something else by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address).  
`Unlock()` and `Lock()` can be speed-efficient if multiple `Patch()` calls are required.
### PatchNop()
``` cpp
virtual void PatchNop(uintptr_t rav, uint32_t size) const;
```
Replace the specified memory area on `NOP` by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address).  
`Unlock()` and `Lock()` can be speed-efficient if multiple `PatchNop()` calls are required.
### PatchJump()
``` cpp
virtual void PatchJump(uintptr_t rav_from, uintptr_t rav_to) const;
```
Sets up a jump `JMP` from address memory one to another by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address).
### PatchCall()
``` cpp
virtual void PatchCall(uintptr_t rav_from, uintptr_t rav_to) const;
```
Sets up a jump `CALL` from address memory one to another by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address).
### PatchMovFromRax()
``` cpp
virtual void PatchMovFromRax(uintptr_t rav_from, uintptr_t rav_to) const;
```
In the specified memory address, writes `mov rax, rav_to` by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address).
### DetourJump()
``` cpp
virtual bool DetourJump(uintptr_t rav, uintptr_t function) const;
template<class T> bool DetourJump(uintptr_t rav, T function) const;
```
Sets up a jump `JMP` from address memory one to another, over a trampoline by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address). 
It cannot be used in an area where the `Unlock()` function has been applied.
### DetourCall()
``` cpp
virtual bool DetourCall(uintptr_t rav, uintptr_t function) const;
template<class T> bool DetourCall(uintptr_t rav, T function) const;
```
Sets up a jump `CALL` from address memory one to another, over a trampoline by [RVA offsets](https://stackoverflow.com/questions/2170843/va-virtual-address-rva-relative-virtual-address).
It cannot be used in an area where the `Unlock()` function has been applied.
### DetourFunction()
``` cpp
virtual uintptr_t DetourFunction(uintptr_t rav, uintptr_t function) const;
```
The same as `DetourJump()`, but returns the address of the original function with the jump offset. 
> [!CAUTION]
> The instruction/Instructions must be `5 bytes`, if you do not follow this, it will lead to the offset falling into the remainder of some instruction and will not be recognized by the processor as it should.
### DetourFunctionClass()
``` cpp
template<class T> uintptr_t DetourFunctionClass(uintptr_t rav, T function) const
```
Same `DetourFunction()`. But convenient because of the template.
### Unlock()
``` cpp
virtual void Unlock();
virtual void Unlock(uintptr_t base, uint64_t size);
```
Removes write protection from the specified memory area.
> [!CAUTION]
> You should definitely restore this by calling the `Lock()` function.
### Lock()
``` cpp
virtual void Lock(uintptr_t base, uint64_t size);
```
Restore write protection for the specified memory area.
### IsLock()
``` cpp
virtual bool IsLock(uintptr_t base, uint64_t size) const;
```
Returns if write protection is installed in the specified memory area.
## Console
Output of formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf) in **Log Window**.  
It is not recommended to use, use the functions instead `_CONSOLE()` or `_CONSOLEVA()`.
### InputLog()
``` cpp
virtual void InputLog(const char* Format, ...);
```
Output of formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf).
### InputLogVa()
``` cpp
virtual void InputLogVa(const char* Format, va_list Va);
```
Output of formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf) via [std::va_list](https://en.cppreference.com/w/cpp/utility/variadic/va_list).
## DebugLog
Output of text/formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf) in file `.log` this plugin.  
It is not recommended to use, use the functions instead `_FATALERROR()`, `_ERROR()`, `_WARNING()`, `_MESSAGE()`, `_DMESSAGE()`.
### Message()
``` cpp
virtual void Message(const char* message, bool newLine = true);
virtual void Message(const wchar_t* message, bool newLine = true);
```
Writes the text in file `.log` this plugin.  
### FormattedMessage()
``` cpp
virtual void FormattedMessage(const char* fmt, ...);
virtual void FormattedMessage(const wchar_t* fmt, ...);
```
Writes the formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf) in file `.log` this plugin.  
### FormattedMessageVa()
``` cpp
virtual void FormattedMessageVa(const char* fmt, va_list args);
virtual void FormattedMessageVa(const wchar_t* fmt, va_list args);
```
Writes the formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf) in file `.log` this plugin via [std::va_list](https://en.cppreference.com/w/cpp/utility/variadic/va_list).
### LogVa()
``` cpp
virtual void LogVa(DebugLogMessageLevel level, const char* fmt, va_list args);
virtual void LogVa(DebugLogMessageLevel level, const wchar_t* fmt, va_list args);
```
Writes the formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf) in file `.log` this plugin via [std::va_list](https://en.cppreference.com/w/cpp/utility/variadic/va_list). The error type is taken into account.
### Log()
``` cpp
virtual void Log(DebugLogMessageLevel level, const char* fmt, ...);
virtual void Log(DebugLogMessageLevel level, const wchar_t* fmt, ...);
```
Writes the formatted text according to the C98 specification, see [std::printf()](https://en.cppreference.com/w/cpp/io/c/fprintf) in file `.log` this plugin. The error type is taken into account.
## Engine
The core of **CKPE**.
### GetModuleBase()
``` cpp
virtual uintptr_t GetModuleBase() const;
```
Returns start address memory `CreationKit.exe`.
### GetModuleSize()
``` cpp
virtual uint64_t GetModuleSize() const;
```
Returns size address memory for `CreationKit.exe`.
### GetEditorVersion()
``` cpp
virtual EDITOR_EXECUTABLE_TYPE GetEditorVersion() const;
```
Returns index of the editor version.
### HasAVX2()
``` cpp
virtual bool HasAVX2() const;
```
Returns if the processor supports the instructions **AVX2**.
### HasSSE41()
``` cpp
virtual bool HasSSE41() const;
```
Returns if the processor supports the instructions **SSE4_1**.
### HasCommandRun()
``` cpp
virtual bool HasCommandRun() const;
```
Returns if **CK** launched via **CLI**.
### GetSection()
``` cpp
virtual Section GetSection(uint32_t nIndex) const;
```
Returns region `.text`, `.data`, `.rdata` sections. Look at `SECTION_TEXT`, `SECTION_DATA_READONLY`, `SECTION_DATA`.
### GetSystemVersion()
``` cpp
virtual OsVersion GetSystemVersion() const;
```
Returns OS version.
### HasPatch()
``` cpp
virtual bool HasPatch(const char* lpstrName) const;
```
Returns whether the patch is installed by name.
### HasPlugin()
``` cpp
virtual bool HasPlugin(const char* lpstrName) const;
```
Returns whether the plugin is installed by name.
### HasHyperThreads()
``` cpp
virtual bool HasHyperThreads() const noexcept;
```
Returns if the processor supports **Hyper Threads**.
### GetTotalThreadsProcessor()
``` cpp
virtual unsigned char GetTotalThreadsProcessor() const noexcept;
```
Returns number threads of the processor.
### GetTotalLogicalCores()
``` cpp
virtual unsigned char GetTotalLogicalCores() const noexcept;
```
Returns number logical cores of the processor.
### GetTotalPhysicalCores()
``` cpp
virtual unsigned char GetTotalPhysicalCores() const noexcept;
```
Returns number physical cores of the processor.
## DialogManager
The dialog manager will allow you to add new dialogs.
### HasDialog()
``` cpp
virtual bool HasDialog(const LONG_PTR uid) const;
```
Returns true if exist the dialog in the manager by index (Index in resources **CreationKit.exe**).
### AddDialog()
``` cpp
virtual bool AddDialog(const String& json_file, const ULONG_PTR uid);
```
Adds the dialog from a file `.json`.
### AddDialogByCode()
``` cpp
virtual bool AddDialogByCode(const String& json_code, const ULONG_PTR uid);
```
Adds the dialog from a text in json format.
### GetDialog()
``` cpp
virtual void* GetDialog(const ULONG_PTR uid);
```
Get an index dialog (Index in resources **CreationKit.exe**). Returns a pointer to the **jDialog** object.
### Empty()
``` cpp
virtual bool Empty() const;
```
In a normal installation, it is always `true`.
### LoadFromFilePackage()
``` cpp
virtual void LoadFromFilePackage(const char* fname);
```
Read the `.pak` file and add dialogs from it.
### PackToFilePackage()
``` cpp
virtual void PackToFilePackage(const char* fname, const char* dir);
```
A function for internal needs that packages dialogs in `.pak` file. It is more convenient to use [7-Zip](https://www.7-zip.org/), since `.pak` is `.zip`. A reference to the game [Quake III Arena](https://github.com/id-Software/Quake-III-Arena).
## DynamicCast
Dynamic conversion objects classes using **RTTI**. **NiRTTI** no supported.
### Dump()
``` cpp
virtual bool Dump(const char* FileName) const;
```
Writes the **RTTI** info to the file.
### Cast()
``` cpp
virtual void* Cast(const void* InPtr, long VfDelta, const char* lpstrFromType, const char* lpstrTargetType, bool isReference = false);
```
Convert a class to a parent class. Use caches for speed the same type of conversions more objects.  
> [!TIP]
> Can convert `class TESObjectCELL` to `class TESFullName`.
### CastNoCache()
``` cpp
virtual void* CastNoCache(const void* InPtr, long VfDelta, const char* lpstrFromType, const char* lpstrTargetType, bool isReference = false);
```
Convert a class to a parent class.  
> [!TIP]
> Can convert `class TESObjectCELL` to `class TESFullName`.
## RegistratorWindow
The class manager window registration in the **CKPE** system, you can get windows such as `RenderWindow`, `ObjectWindow's` and others.
### Has()
``` cpp
virtual bool Has(HWND hWnd) const;
```
Returns whether the **CKPE** is aware of the window.
### HasMajor()
``` cpp
virtual bool HasMajor(HWND hWnd) const;	
```
Returns if window is major. Major window such as `RenderWindow`, `ObjectWindow's`.
### Get()
``` cpp
virtual HWND Get(uint32_t Id) const;
```
Get a default window by index, number of windows is currently not implemented.
### GetMajor()
``` cpp
virtual HWND GetMajor(const char* sName) const;
```
Get a major window by name.