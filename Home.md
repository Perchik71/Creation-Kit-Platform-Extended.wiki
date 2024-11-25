<p align="center">
  <img src="https://github.com/Perchik71/Creation-Kit-Platform-Extended/blob/master/Resources/logo.png" alt="Creation Kit Platform Extended" border="0" width="300px">
</p>  

[![MSBuild](https://github.com/Perchik71/Creation-Kit-Platform-Extended/actions/workflows/msbuild.yml/badge.svg?branch=master)](https://github.com/Perchik71/Creation-Kit-Platform-Extended/actions/workflows/msbuild.yml) 
![GitHub top language](https://img.shields.io/github/languages/top/perchik71/Creation-Kit-Platform-Extended) 
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/perchik71/Creation-Kit-Platform-Extended/master) 
![GitHub License](https://img.shields.io/github/license/perchik71/Creation-Kit-Platform-Extended) 
![GitHub repo size](https://img.shields.io/github/repo-size/perchik71/Creation-Kit-Platform-Extended?color=rgb(170%2C40%2C80)) 
![GitHub Downloads (all assets, latest release)](https://img.shields.io/github/downloads/perchik71/Creation-Kit-Platform-Extended/latest/total?color=rgb(00%2C150%2C100))  

**CKPE** a shared source powerful platform makes numerous fixes and improvements to the Creation Kit editor from **Bethesda**, includes editor support for games such as **Skyrim Special Edition**, **Fallout 4**, **Starfield**, is a successor to the [SSE CKFixes](https://github.com/Nukem9/skyrimse-test), [SSE CKFixes Update](https://github.com/Perchik71/SkyrimSETest), [FO4 CKFixes](https://github.com/Perchik71/Fallout4Test) projects, also [Unicode patch for SSE CK 1.5.73](https://github.com/Perchik71/usse_test) which started it all for the author of **perchik71**.  

[CKPE Loader](https://github.com/Perchik71/Creation-Kit-Platform-Extended/wiki/CKPE-Loader) page  
[CKPE Plugins](https://github.com/Perchik71/Creation-Kit-Platform-Extended/wiki/CKPE-Plugin) page  
[CKPE FAQ](https://github.com/Perchik71/Creation-Kit-Platform-Extended/wiki/CKPE-FAQ) page  

# Brief
<p align="left">
<img src="https://github.com/Perchik71/Creation-Kit-Platform-Extended/blob/master/Resources/ckpe_ai.png" alt="Creation Kit Platform Extended" border="0" align="left" height=260>
</p>  

The important thing that CKPE adds and fixes:  
:white_check_mark: Fast file loading  
:white_check_mark: Interception of warning messages in the log  
:white_check_mark: Unicode support  
:white_check_mark: Multiple UI Fix and etc  
:white_check_mark: Dark theme  
:white_check_mark: Create master files and open them as plugins  
:white_check_mark: Opening plugins as master files if they are in dependencies  
:white_check_mark: Filtering by active forms and cell  
:white_check_mark: Filtering mods in the Data dialog  
:white_check_mark: Many other fixes are also from the author of [@Nukem9](https://github.com/Nukem9)  

<table>
  <caption>
    At the moment, the platform supports <b>CK</b> version:
  </caption>
  <thead>
    <tr>
      <th scope="col">Version</th>
      <th scope="col">State</th>
      <th scope="col">Version</th>
      <th scope="col">State</th>
      <th scope="col">Version</th>
      <th scope="col">State</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" colspan="2">Skyrim SE</th>
      <th scope="row" colspan="2">Fallout 4</th>
      <th scope="row" colspan="2">Starfield</th>
    </tr>
    <tr>
      <td>1.5.3.0</td>
      <td>Deprecated</td>
      <td>1.10.162.0</td>
      <td>Active</td>
      <td>1.13.61.0</td>
      <td>Deprecated</td>
    </tr>
    <tr>
      <td>1.5.73.0</td>
      <td>Active</td>
      <td>1.10.943.1</td>
      <td>Deprecated</td>
      <td>1.14.70.0</td>
      <td>Deprecated</td>
    </tr>
    <tr>
      <td>1.6.438.0</td>
      <td>Deprecated</td>
      <td>1.10.982.3</td>
      <td>Active</td>
      <td>1.14.74.0</td>
      <td>Active</td>
    </tr>
    <tr>
      <td>1.6.1130.0</td>
      <td>Active</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>1.6.1378.1</td>
      <td>Active</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row" colspan="2">Status platform</th>
      <th scope="row" colspan="2">Status platform</th>
      <th scope="row" colspan="2">Status platform</th>
    </tr>
    <tr>
      <th scope="row" colspan="2">Stable</th>
      <th scope="row" colspan="2">Stable</th>
      <th scope="row" colspan="2">Stable</th>
    </tr>
  </tfoot>
</table>
Marked as <b>deprecated</b>, means that there will be nothing new for these versions, is not recommended to use these versions, they may not be stable.

# Settings
For hide errors, create a file *`CreationKitPlatformExtendedMessagesBlacklist.txt`*.  
**IMPORTANT**: Errors should be copied from the mod's Log window and one error is one line. The file must be in **ANSI** encoding.  

*`CreationKitPlatformExtended.ini`* is main file with the settings, be sure to read.  

For experienced users, you can exclude patches from the installation, create a file *`CreationKitPlatformExtendedFilter.txt`*.  
Each new line of patch name, name of patches can be viewed in your log file *`CreationKitPlatformExtended.log`* or *`CreationKitPlatformExtended<Num>.log`*.  
> [!IMPORTANT] 
> You can get CTD if you exclude an important patch, there are also patches dependent on other patches, **CKPE** will not allow them to be installed.

# Unicode
**`ONLY SURROGATE`**: Support for English and native languages without special characters.
For understanding, the application uses the ancient **`ANSI`** type string representation. The idea is to feed the text already in your native encoding. When loading `.esp`, `.esl`, `.esm` files all strings are translated from **`UTF-8`** to **`WinCP`**, and when saved back. **`WinCP`** is the current encoding in your operating system.  

> [!IMPORTANT] 
> In **`Win10`** or newer, in the language settings, there is now an option to work with **`UTF-8`**, you need to turn it off otherwise there will be only **`?`**.

# Support
For questions, consider using [Nexus Mods](https://www.nexusmods.com/) mod pages, or [Reddit](https://www.reddit.com/), or [Collective Modding Discord Server](https://discord.gg/pF9U5FmD6w) in the -mod-creations-talk channel.  
For bug reports and feature requests, please use **GitHub** [issues](https://github.com/Perchik71/Creation-Kit-Platform-Extended/issues) for this project.

# Security
**CKPE** based on a Windows vulnerability related to fake with winhttp system library, contains export links to the original functions, however, operating system must be on the C drive, under no circumstances should you replace the system file. If you have an antivirus installed, you must specify the folder with the installed **CKPE** as an exception, or add **CKPE** files as a trust files. There is no malicious code here, you can compile it yourself, study the code yourself, take me word for it or leave.  

# Contributing
This project welcomes contributions and suggestions. Contributions require you to agree to a **GPLv3 license**. For details, visit [CKPE License](https://github.com/Perchik71/Creation-Kit-Platform-Extended?tab=GPL-3.0-1-ov-file#readme).

# Credits
Thanks to [Nukem9](https://github.com/Nukem9) for [SSE CKFixes](https://github.com/Nukem9/skyrimse-test) many of his developments and found signatures are used in this project.  
Thanks to [adzm](https://github.com/adzm) for [custom menu](https://github.com/adzm/win32-custom-menubar-aero-theme) what I have long wanted to do myself.  
Thanks to [yak3d](https://github.com/yak3d) for contribution and development of workflow.  

# License
All content and source code for this project are subject to the terms of the [GPLv3 License](https://opensource.org/license/gpl-3-0), exclude [MyFirstPlugin](https://github.com/Perchik71/Creation-Kit-Platform-Extended/tree/master/Plug-ins/MyFirstPlugin) of the [MIT License](http://opensource.org/licenses/MIT).