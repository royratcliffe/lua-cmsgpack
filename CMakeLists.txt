cmake_minimum_required(VERSION 3.22)
project(lua-cmsgpack)
set(LUA_DIR "${CMAKE_INSTALL_PREFIX}" CACHE PATH "Path to the Lua installation")
include_directories("${LUA_DIR}/include")
add_compile_definitions(LUA_BUILD_AS_DLL LUA_LIB)
add_library(cmsgpack MODULE lua_cmsgpack.c)

# Install without the "lib" prefix for the module.
set_target_properties(cmsgpack PROPERTIES PREFIX "")

add_library(lua SHARED IMPORTED GLOBAL)
set_target_properties(lua PROPERTIES IMPORTED_IMPLIB "${LUA_DIR}/lib/lua.lib")
target_link_libraries(cmsgpack lua)
install(TARGETS cmsgpack DESTINATION "${CMAKE_INSTALL_BINDIR}")
