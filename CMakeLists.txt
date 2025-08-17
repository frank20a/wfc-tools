cmake_minimum_required(VERSION 4.0)
project(wsl-tools-example VERSION 0.0.1 LANGUAGES CXX)

# Set the C++ standard to C++17
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# Allow custom CMake modules
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

# Build library
add_library(wfc-tools
  temp.cpp
)

# Add headers
target_include_directories(wfc-tools PUBLIC 
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

# Build examples
option(BUILD_EXAMPLES "Build example programs" OFF)
if(BUILD_EXAMPLES)
  add_subdirectory(examples)
endif()

# Build tests
option(BUILD_TESTS "Build tests" OFF)
if(BUILD_TESTS)
  enable_testing()
  add_subdirectory(tests)
endif()