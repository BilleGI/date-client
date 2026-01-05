cmake_minimum_required(VERSION 3.21)

project(cliDate LANGUAGES CXX)

set(INCLUDE_PATH ./include)
set(SRC_PATH ./src)

file(GLOB_RECURSE CPP_SOURCE_FILES ${SRC_PATH}/*.c ${SRC_PATH}/*.cpp)
file(GLOB_RECURSE HPP_HEADER_FILES ${INCLUDE_PATH}/*.h ${INCLUDE_PATH}/*.hpp)

add_executable(cliDate ${CPP_SOURCE_FILES} ${HPP_SOURCE_FILES})
target_link_libraries(cliDate ionet)
target_link_libraries(cliDate config)
