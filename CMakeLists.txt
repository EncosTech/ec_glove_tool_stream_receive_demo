cmake_minimum_required(VERSION 3.16)
project(ec_glove_stream_servers LANGUAGES CXX)
include(CTest)

foreach(_server IN ITEMS tcp_server udp_server)
  add_executable(${_server} ${_server}.cpp)
  set_target_properties(${_server} PROPERTIES
    CXX_STANDARD 17 CXX_STANDARD_REQUIRED ON CXX_EXTENSIONS OFF)
  target_compile_options(${_server} PRIVATE -Wall -Wextra -Wpedantic -Werror)
endforeach()

if(BUILD_TESTING)
  find_package(Python3 COMPONENTS Interpreter QUIET)
  if(Python3_Interpreter_FOUND)
    add_test(NAME ec_glove_stream_server_test
      COMMAND ${Python3_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/tests/stream_server_test.py
        $<TARGET_FILE:tcp_server> $<TARGET_FILE:udp_server>)
    set_tests_properties(ec_glove_stream_server_test PROPERTIES TIMEOUT 30)
  endif()
endif()
