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
