# SPDX-License-Identifier: LicenseRef-CSSL-1.0
cmake_minimum_required(VERSION 3.10)
project(lmf_trp_tests LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
get_filename_component(SRC_TOP_DIR "${CMAKE_CURRENT_LIST_DIR}/../../src" ABSOLUTE)
set(MOUNTED_COMMON common-src)
add_subdirectory(${SRC_TOP_DIR}/nrppa nrppa)
add_executable(trp_information_test trp_information_test.cpp
  ${SRC_TOP_DIR}/lmf_app/lmf_trp.cpp)
target_include_directories(trp_information_test PRIVATE
  ${SRC_TOP_DIR}/lmf_app ${SRC_TOP_DIR}/nrppa)
target_link_libraries(trp_information_test PRIVATE NRPPA)
enable_testing()
add_test(NAME trp_information COMMAND trp_information_test)
