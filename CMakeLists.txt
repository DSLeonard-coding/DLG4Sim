#  D.S. Leonard 2026 MIT
cmake_minimum_required(VERSION 3.15)

#You should keep the name the same even if you fork, so you can just change the URL in project-sources.cmake:
project("DLG4Sim") 

file(GLOB GLOB_SRCS CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cc"
)

add_library(${PROJECT_NAME} INTERFACE)

target_include_directories(${PROJECT_NAME} INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

target_sources(${PROJECT_NAME} INTERFACE ${GLOB_SRCS})
