cmake_minimum_required(VERSION 3.10)

# Choose toolkit: "gcc" or "llvm"
if(NOT TOOLKIT)
    set(TOOLKIT "gcc")
endif()

if(TOOLKIT STREQUAL "gcc")
    set(CMAKE_C_COMPILER "C:/Qt/Tools/mingw1310_64/bin/gcc.exe")
    set(CMAKE_CXX_COMPILER "C:/Qt/Tools/mingw1310_64/bin/g++.exe")
elseif(TOOLKIT STREQUAL "llvm")
    set(CMAKE_C_COMPILER "C:/Qt/Tools/llvm-mingw1706_64/bin/clang.exe")
    set(CMAKE_CXX_COMPILER "C:/Qt/Tools/llvm-mingw1706_64/bin/clang++.exe")
endif()

project(Calendar)

set(CMAKE_C_STANDARD 17)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(calendar main.cpp)