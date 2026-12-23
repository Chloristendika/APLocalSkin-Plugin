cmake_minimum_required(VERSION 3.22)
project(APLocalSkin LANGUAGES CXX)

find_package(CabbirdSDK 1 CONFIG REQUIRED)
# Cabbird manually maps plugin images and requires the dynamic MSVC runtime (/MD, /MDd).
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")

set(plugin_manifest "${CMAKE_CURRENT_SOURCE_DIR}/plugins/APLocalSkin/manifest.json")
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${plugin_manifest}")
file(READ "${plugin_manifest}" plugin_manifest_json)
foreach(field IN ITEMS id name author version)
    string(JSON PLUGIN_${field} GET "${plugin_manifest_json}" ${field})
    string(REPLACE "\\" "\\\\" PLUGIN_${field} "${PLUGIN_${field}}")
    string(REPLACE "\"" "\\\"" PLUGIN_${field} "${PLUGIN_${field}}")
endforeach()
configure_file(cmake/plugin_metadata.hpp.in generated/plugin_metadata.hpp @ONLY)

cabbird_add_plugin(APLocalSkin
    SOURCES plugins/APLocalSkin/plugin.cpp
        plugins/APLocalSkin/runtime.cpp
        plugins/APLocalSkin/world.cpp
        plugins/APLocalSkin/world_dorm.cpp
        plugins/APLocalSkin/world_wardrobe.cpp
    MANIFEST "${plugin_manifest}"
    PACKAGE_NAME APLocalSkin
    OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/packages/APLocalSkin")
target_compile_features(APLocalSkin PRIVATE cxx_std_20)
target_include_directories(APLocalSkin PRIVATE
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
    "${CMAKE_CURRENT_SOURCE_DIR}/third_party")
if(MSVC)
    target_compile_options(APLocalSkin PRIVATE /utf-8)
endif()
