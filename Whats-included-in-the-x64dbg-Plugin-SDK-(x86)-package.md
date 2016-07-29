## Overview

Whats included in the x64dbg Plugin SDK (x86) package:

* Masm32 version of the x64dbg Plugin SDK found in the pluginsdk folder
* RadASM testplugin project and files as a working example of how to use the x64dbg Plugin SDK
* RadASM template for creating your own x32dbg plugins.
* RadASM code completion files for easy use of the x64dbg Plugin SDK

## x64dbg Plugin SDK For x86 Assembler

The files that comprise this version of the x64dbg Plugin SDK For x86 Assembler are:

* `pluginsdk\include\x64dbgpluginsdk.inc` - _Main include file - see below on how to use._
* `pluginsdk\include\x32dbg.inc` - _x32dbg masm style include converted from x64dbg source files_
* `pluginsdk\include\x32bridge.inc` - _x32bridge masm style include converted from x64dbg bridgemain.h_
* `pluginsdk\include\dbghelp_x86.inc` - _dbghelp_x86 masm style include_
* `pluginsdk\include\TitanEngine_x86.inc` - _TitanEngine masm style include converted from TitanEngine.h_
* `pluginsdk\lib\x32dbg.lib` - _x32dbg library from the x64dbg source for x32dbg.dll_
* `pluginsdk\lib\x32bridge.lib` - _x32bridge library from the x64dbg source for x32bridge.dll_
* `pluginsdk\lib\dbghelp_x86.lib` - _dbghelp_x86 library from x64dbg source for dbghelp.dll_
* `pluginsdk\lib\TitanEngine_x86.lib` - _TitanEngine library from the x64dbg source for TitanEngine.dll_

## Extras

The files that are included in the extra folder are:

* `install.bat` - _Copies the pluginsdk files to your Masm32 folders (lib, include)_
* `masmApiCall.api` - _RadASM code completion file for api calls (for Masm32)_
* `masmApiConst.api` - _RadASM code completion file for constants (for Masm32)_
* `masmApiStruct.api` - _RadASM code completion file for structures (for Masm32)_
* `x32dbgplugin.tpl` - _RadASM 32bit x64dbg plugin template for easy project creation_