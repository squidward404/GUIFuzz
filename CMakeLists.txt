cmake_minimum_required(VERSION 3.14)

project(GUIfuzz C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

include(FetchContent)

# 1. Find libcurl
find_package(CURL REQUIRED)

# 2. Fetch NAppGUI
FetchContent_Declare(
    nappgui
    GIT_REPOSITORY https://github.com/frang75/nappgui_src.git
    GIT_TAG main
)

FetchContent_MakeAvailable(nappgui)

# 3. Wordlist
file(MAKE_DIRECTORY
    ${CMAKE_SOURCE_DIR}/WordLists
)

file(DOWNLOAD
    https://raw.githubusercontent.com/danielmiessler/SecLists/master/Discovery/Web-Content/common.txt
    ${CMAKE_SOURCE_DIR}/WordLists/common.txt
    SHOW_PROGRESS
)

# 4. GUIfuzz executable
add_executable(GUIfuzz
    src/main.c
)

# 5. Include directories
target_include_directories(GUIfuzz PRIVATE
    ${CMAKE_SOURCE_DIR}/include
)

# 6. Link libcurl
target_link_libraries(GUIfuzz PRIVATE
    CURL::libcurl
)

# 7. NAppGUI libraries
target_link_directories(GUIfuzz PRIVATE
    ${CMAKE_BINARY_DIR}/Debug/lib
)

target_link_libraries(GUIfuzz PRIVATE
    ${CMAKE_BINARY_DIR}/Debug/lib/libgui.a
    ${CMAKE_BINARY_DIR}/Debug/lib/libosgui.a
    ${CMAKE_BINARY_DIR}/Debug/lib/libosapp.a
    ${CMAKE_BINARY_DIR}/Debug/lib/libdraw2d.a
    ${CMAKE_BINARY_DIR}/Debug/lib/libgeom2d.a
    ${CMAKE_BINARY_DIR}/Debug/lib/libcore.a
    ${CMAKE_BINARY_DIR}/Debug/lib/libosbs.a
    ${CMAKE_BINARY_DIR}/Debug/lib/libsewer.a
)

add_dependencies(GUIfuzz gui osgui osapp draw2d geom2d core osbs sewer)