#
# Copyright (C) 2026, Rational Matter Ltd. All rights Reserved
#
# This software and/or source code may be used, copied and/or disseminated only with the written
# permission of Rational Matter Ltd, or in accordance with the terms and conditions stipulated in the
# agreement/contract under which the software and/or source code has been supplied by Rational Matter Ltd or
# its affiliates. Unauthorized use, copying, or dissemination of this file, via any medium, is strictly
# prohibited, and will constitute an infringement of copyright.
#

# very simple cmake to build glpk (and do not deal with makefiles)

cmake_minimum_required(VERSION 3.12)

set(GLPK "GLPK")

project(${GLPK})

file(GLOB_RECURSE SRC_FILES ${CMAKE_CURRENT_SOURCE_DIR}/src/*.c)

add_library(${GLPK} ${SRC_FILES})

# GLPK (and bundled components like AMD/zlib) is vendor code and can be noisy
# under AppleClang. We intentionally suppress a few warning classes here to
# keep iOS builds readable and avoid drowning out warnings from our own code.
target_compile_options(${GLPK} PRIVATE
    $<$<C_COMPILER_ID:AppleClang,Clang>:-Wno-shorten-64-to-32>
    $<$<C_COMPILER_ID:AppleClang,Clang>:-Wno-logical-op-parentheses>
    $<$<C_COMPILER_ID:AppleClang,Clang>:-Wno-unused-value>
    $<$<C_COMPILER_ID:AppleClang,Clang>:-Wno-shift-negative-value>
)

target_include_directories(${GLPK} PRIVATE 
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/src/amd
    ${CMAKE_CURRENT_SOURCE_DIR}/src/bflib
    ${CMAKE_CURRENT_SOURCE_DIR}/src/colamd
    ${CMAKE_CURRENT_SOURCE_DIR}/src/env
    ${CMAKE_CURRENT_SOURCE_DIR}/src/minisat
    ${CMAKE_CURRENT_SOURCE_DIR}/src/misc
    ${CMAKE_CURRENT_SOURCE_DIR}/src/mpl
    ${CMAKE_CURRENT_SOURCE_DIR}/src/simplex)

install(TARGETS ${GLPK})
