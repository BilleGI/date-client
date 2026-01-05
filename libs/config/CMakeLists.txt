cmake_minimum_required(VERSION 3.21)

project(config)

set(INCLUDE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/include)

file(GLOB_RECURSE HEADER_FILES ${INCLUDE_PATH}/*.h ${INCLUDE_PATH}/*.hpp)

add_library(config INTERFACE ${HEADER_FILES})
target_include_directories(config INTERFACE ${INCLUDE_PATH})

