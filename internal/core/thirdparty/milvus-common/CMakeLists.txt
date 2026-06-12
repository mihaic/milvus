#-------------------------------------------------------------------------------
# Copyright (C) 2019-2020 Zilliz. All rights reserved.
#
# Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance
# with the License. You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software distributed under the License
# is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express
# or implied. See the License for the specific language governing permissions and limitations under the License.
#-------------------------------------------------------------------------------

milvus_add_pkg_config("milvus-common")
set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY INCLUDE_DIRECTORIES "")
set( MILVUS-COMMON-VERSION 2eb54ae )
set( GIT_REPOSITORY "https://github.com/zilliztech/milvus-common.git")

message(STATUS "milvus-common repo: ${GIT_REPOSITORY}")
message(STATUS "milvus-common version: ${MILVUS-COMMON-VERSION}")

message(STATUS "Building milvus-common-${MILVUS-COMMON-VERSION} from source")
message(STATUS ${CMAKE_BUILD_TYPE})

set(WITH_JAEGER ON CACHE BOOL "" FORCE )

FetchContent_Declare(
        milvus-common
        GIT_REPOSITORY  ${GIT_REPOSITORY}
        GIT_TAG         ${MILVUS-COMMON-VERSION}
        SOURCE_DIR      ${CMAKE_CURRENT_BINARY_DIR}/milvus-common-src
        BINARY_DIR      ${CMAKE_CURRENT_BINARY_DIR}/milvus-common-build
        DOWNLOAD_DIR    ${THIRDPARTY_DOWNLOAD_PATH} )

FetchContent_GetProperties( milvus-common )
if ( NOT milvus-common_POPULATED )
    FetchContent_Populate( milvus-common )
    # Adding the following target:
    # milvus-common
    add_subdirectory( ${milvus-common_SOURCE_DIR}
                      ${milvus-common_BINARY_DIR} )
endif()

set( MILVUS_COMMON_INCLUDE_DIR ${milvus-common_SOURCE_DIR}/include CACHE INTERNAL "Path to milvus-common include directory" )

# Knowhere (built as a sibling thirdparty project via add_subdirectory) consumes
# milvus-common through `find_package(milvus-common REQUIRED)` and the imported
# target `milvus-common::milvus-common`. Because we build milvus-common from
# source in this tree instead of consuming it as a packaged/conan dependency,
# neither the find_package config nor the namespaced target exist by default.
#
# Expose the in-tree build to find_package() via CMake's find-package redirect
# directory and provide an INTERFACE wrapper that links the real `milvus-common`
# target and carries its public include directory. The wrapper is emitted into
# the redirect config so it is created in the scope of the consumer
# (knowhere) when find_package() is evaluated.
if ( DEFINED CMAKE_FIND_PACKAGE_REDIRECTS_DIR )
    file( WRITE "${CMAKE_FIND_PACKAGE_REDIRECTS_DIR}/milvus-common-config.cmake"
"if(NOT TARGET milvus-common::milvus-common)
    add_library(milvus-common::milvus-common INTERFACE IMPORTED)
    set_target_properties(milvus-common::milvus-common PROPERTIES
        INTERFACE_LINK_LIBRARIES milvus-common
        INTERFACE_INCLUDE_DIRECTORIES \"${MILVUS_COMMON_INCLUDE_DIR}\")
endif()
" )
    file( WRITE "${CMAKE_FIND_PACKAGE_REDIRECTS_DIR}/milvus-common-config-version.cmake"
"set(PACKAGE_VERSION 1.0.0)
set(PACKAGE_VERSION_COMPATIBLE TRUE)
set(PACKAGE_VERSION_EXACT TRUE)
" )
else()
    message( WARNING "CMAKE_FIND_PACKAGE_REDIRECTS_DIR is not defined (CMake < 3.24); "
                     "knowhere's find_package(milvus-common) may fail." )
endif()
