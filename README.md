# Lua MessagePack
Compiles and installs `lua-cmsgpack.dll` so that the digital combat simulator can load and call MessagePack functions, e.g.
```lua
local cmsgpack = require "cmsgpack"
local packed = cmsgpack.pack{}
local unpacked = cmsgpack.unpack(packed)
assert(packed == "\144")
assert(#unpacked == 0)
```
In this snippet, the code packs an empty table. It encodes as an empty array. Unpacking it recovers a copy of the original empty table.

## LUA path
In order for Lua's `require` to successfully find the library, add the following to the Lua C path, `LUA_CPATH`. Note the last component matching the wildcard DLL pattern.
```
;;C:\Users\r0y\OneDrive\digitalcombatsimulator.world\lib\?.dll
```

## DLL export
On Windows, the `CMakeLists.txt` needs additional compile-time definitions in order to enable DLL export for the `luaopen` functions, or in other words:
```cmake
add_compile_definitions(LUA_BUILD_AS_DLL LUA_LIB)
```
Both defines enable the `LUALIB_API` definition with export.

## References
* [GitHub repo](https://github.com/antirez/lua-cmsgpack)