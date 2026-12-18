cmake_minimum_required(VERSION 3.10)
project(i3_snapshot)

set(CMAKE_CXX_STANDARD 17)

# lib/i3ipc++ asks for CMake 3.0, which CMake 4 no longer accepts. Build it
# with the 3.5 policies unless the caller already chose a minimum.
if(NOT DEFINED CMAKE_POLICY_VERSION_MINIMUM)
  set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
endif()
add_subdirectory(lib/i3ipc++)

find_package(PkgConfig REQUIRED)
pkg_check_modules(JSONCPP REQUIRED jsoncpp)

include_directories(${I3IPCpp_INCLUDE_DIRS} ${JSONCPP_INCLUDE_DIRS} lib/base64)
link_directories(${I3IPCpp_LIBRARY_DIRS})

add_executable(i3-snapshot src/main.cpp lib/base64/base64.cpp)

target_link_libraries(i3-snapshot ${I3IPCpp_LIBRARIES})

enable_testing()
add_test(NAME restore-dry-run
  COMMAND sh ${CMAKE_CURRENT_SOURCE_DIR}/tests/restore-dry-run.sh $<TARGET_FILE:i3-snapshot>
)

install(TARGETS i3-snapshot
  RUNTIME DESTINATION bin
)