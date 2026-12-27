find_package(Vulkan REQUIRED)

file(GLOB_RECURSE ENGINE_SOURCES CONFIGURE_DEPENDS "*.c")

add_library(engine SHARED ${ENGINE_SOURCES})

target_include_directories(engine PUBLIC src)
target_compile_options(engine PUBLIC $<$<C_COMPILER_ID:Clang>:-fdeclspec>)

target_compile_definitions(engine PRIVATE REXPORT $<$<CONFIG:Debug>:_DEBUG>)
target_link_libraries(engine PRIVATE Vulkan::Vulkan)
target_compile_options(engine PRIVATE -Werror=return-type)

if(WIN32)
    target_link_libraries(engine PRIVATE user32)
    target_compile_definitions(engine PUBLIC _CRT_SECURE_NO_WARNINGS)
elseif(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(XLIBS REQUIRED IMPORTED_TARGET x11 xcb x11-xcb xkbcommon)
    target_link_libraries(engine PRIVATE PkgConfig::XLIBS)
    target_link_options(engine PRIVATE LINKER:--no-undefined)
endif()
