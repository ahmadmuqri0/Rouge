file(GLOB_RECURSE TESTBED_SOURCES CONFIGURE_DEPENDS "*.c")

add_executable(testbed ${TESTBED_SOURCES})

target_include_directories(testbed PRIVATE src)
target_compile_definitions(testbed PRIVATE RIMPORT $<$<CONFIG:Debug>:_DEBUG>)
target_link_libraries(testbed PRIVATE engine)

# Find libengine.so relative to the executable
set_target_properties(testbed PROPERTIES BUILD_RPATH_USE_ORIGIN ON)
