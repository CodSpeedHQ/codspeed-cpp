cmake_minimum_required(VERSION 3.10)

set(CODSPEED_VERSION 3.0.1)

project(codspeed VERSION ${CODSPEED_VERSION} LANGUAGES CXX C)

# Specify the C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# Add the include directory
include_directories(include)

include(FetchContent)
FetchContent_Declare(
    instrument_hooks_repo
    GIT_REPOSITORY https://github.com/CodSpeedHQ/instrument-hooks
    GIT_TAG 1ec92c8c9db59db2d0adc37f47d003d3db4e1c64
)
FetchContent_MakeAvailable(instrument_hooks_repo)
FetchContent_GetProperties(instrument_hooks_repo)
if(NOT instrument_hooks_repo_POPULATED)
    FetchContent_Populate(instrument_hooks_repo)
endif()
set(instrument_hooks_SOURCE_DIR ${instrument_hooks_repo_SOURCE_DIR})

# Add the instrument_hooks library
add_library(instrument_hooks STATIC ${instrument_hooks_SOURCE_DIR}/dist/core.c)

# Pin C11: the Zig-generated core.c is rejected under C23 (e.g. GCC 15's default),
# which mangles [[noreturn]] placement in the embedded zig.h.
set_target_properties(
    instrument_hooks
    PROPERTIES C_STANDARD 11 C_STANDARD_REQUIRED ON
)

target_include_directories(
    instrument_hooks
    PUBLIC
        $<BUILD_INTERFACE:${instrument_hooks_SOURCE_DIR}/includes>
        $<INSTALL_INTERFACE:includes>
)

# Option to enable strict warnings (for CI builds)
option(CODSPEED_STRICT_WARNINGS "Enable strict warnings" OFF)

# Suppress warnings for the instrument_hooks library
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    # IMPORTANT: Keep in sync with instrument-hooks/ci.yml (COMMON_CFLAGS)
    set(INSTRUMENT_HOOKS_CFLAGS
        -Wno-format
        -Wno-format-security
        -Wno-unused-but-set-variable
        -Wno-unused-const-variable
        -Wno-type-limits
        -Wno-uninitialized
        # Older Clang lacks -Wunterminated-string-initialization; tolerate the unknown flag.
        -Wno-unknown-warning-option
        -Wno-unterminated-string-initialization
        # When cross-compiling:
        -Wno-constant-conversion
        -Wno-incompatible-pointer-types
        -Wno-unused-function
    )

    if(CODSPEED_STRICT_WARNINGS)
        list(PREPEND INSTRUMENT_HOOKS_CFLAGS -Wall -Werror)
    endif()

    target_compile_options(instrument_hooks PRIVATE ${INSTRUMENT_HOOKS_CFLAGS})
elseif(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
    target_compile_options(
        instrument_hooks
        PRIVATE
            /wd4101 # unreferenced local variable (equivalent to -Wno-unused-variable)
            /wd4189 # local variable is initialized but not referenced (equivalent to -Wno-unused-but-set-variable)
            /wd4100 # unreferenced formal parameter (equivalent to -Wno-unused-parameter)
            /wd4245 # signed/unsigned mismatch
            /wd4132 # const object should be initialized
            /wd4146 # unary minus operator applied to unsigned type
    )
endif()

# Add the main library
add_library(
    codspeed
    src/codspeed.cpp
    src/measurement.cpp
    src/walltime.cpp
    src/uri.cpp
    src/workspace.cpp
)

# Link instrument_hooks to codspeed
target_link_libraries(codspeed PRIVATE instrument_hooks)

# Version
add_compile_definitions(CODSPEED_VERSION="${CODSPEED_VERSION}")

# Collect compiler toolchain information for environment reporting
# Use the shared detect_toolchain.sh script (same as Bazel) for consistent output
execute_process(
    COMMAND
        bash "${CMAKE_CURRENT_SOURCE_DIR}/scripts/detect_toolchain.sh"
        "${CMAKE_CXX_COMPILER}" "${CMAKE_BUILD_TYPE}"
    OUTPUT_VARIABLE CODSPEED_TOOLCHAIN_HEADER
    OUTPUT_STRIP_TRAILING_WHITESPACE
    RESULT_VARIABLE DETECT_TOOLCHAIN_RESULT
)
if(DETECT_TOOLCHAIN_RESULT EQUAL 0)
    file(
        WRITE "${CMAKE_CURRENT_BINARY_DIR}/toolchain_info.h"
        "${CODSPEED_TOOLCHAIN_HEADER}\n"
    )
else()
    message(
        WARNING
        "detect_toolchain.sh failed, toolchain info will not be available"
    )
endif()
target_include_directories(codspeed PRIVATE "${CMAKE_CURRENT_BINARY_DIR}")

# Specify the include directories for users of the library
target_include_directories(
    codspeed
    PUBLIC
        $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
        $<BUILD_INTERFACE:${instrument_hooks_SOURCE_DIR}/includes>
)

# Disable valgrind compilation errors
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    # Disable the old-style-cast warning for the specific target
    target_compile_options(codspeed INTERFACE -Wno-old-style-cast)
endif()

# Allow the user to override CODSPEED_ROOT_DIR from the command line
set(CODSPEED_ROOT_DIR "" CACHE PATH "Root directory for Codspeed")

if(NOT CODSPEED_ROOT_DIR)
    execute_process(
        COMMAND git rev-parse --show-toplevel
        OUTPUT_VARIABLE CODSPEED_ROOT_DIR
        OUTPUT_STRIP_TRAILING_WHITESPACE
        RESULT_VARIABLE GIT_COMMAND_RESULT
    )

    if(GIT_COMMAND_RESULT EQUAL 0)
        message(STATUS "Detected Codspeed root directory: ${CODSPEED_ROOT_DIR}")
    else()
        message(
            WARNING
            "CODSPEED_ROOT_DIR will default to PWD at runtime as git detection failed."
        )
    endif()
else()
    message(
        STATUS
        "Using user-specified Codspeed root directory: ${CODSPEED_ROOT_DIR}"
    )
endif()

# Define the CODSPEED_ROOT_DIR macro for the target
target_compile_definitions(
    codspeed
    PRIVATE -DCODSPEED_ROOT_DIR="${CODSPEED_ROOT_DIR}"
)

message(STATUS "Using codspeed root directory: ${CODSPEED_ROOT_DIR}")

# Gives each benchmark file the directory its compiler runs in. Some tools,
# such as ccache with `base_dir`, make `__FILE__` relative to that directory.
# Ninja runs every compiler in the top build directory; Makefiles run it in
# the build directory of the target that owns the file.
# The installed package doesn't get it: this directory belongs to the build
# that compiles codspeed, not to the project that uses the package.
if(CMAKE_GENERATOR MATCHES "Ninja")
    set(CODSPEED_COMPILE_DIR "${CMAKE_BINARY_DIR}")
else()
    set(CODSPEED_COMPILE_DIR "$<TARGET_PROPERTY:BINARY_DIR>")
endif()
target_compile_definitions(
    codspeed
    INTERFACE $<BUILD_INTERFACE:CODSPEED_COMPILE_DIR="${CODSPEED_COMPILE_DIR}">
)

set(CODSPEED_MODE_ALLOWED_VALUES
    "off"
    "instrumentation"
    "simulation"
    "memory"
    "walltime"
)
set(CODSPEED_MODE "off" CACHE STRING "Build mode for Codspeed")
set_property(
    CACHE CODSPEED_MODE
    PROPERTY STRINGS ${CODSPEED_MODE_ALLOWED_VALUES}
)

if(NOT CODSPEED_MODE STREQUAL "off")
    target_compile_definitions(codspeed PUBLIC -DCODSPEED_ENABLED)
    target_compile_definitions(
        codspeed
        PUBLIC -DCODSPEED_MODE_DISPLAY="${CODSPEED_MODE}"
    )

    if(NOT CMAKE_BUILD_TYPE)
        message(
            WARNING
            "CMAKE_BUILD_TYPE is not set. Consider setting it to 'RelWithDebInfo'."
        )
    elseif(NOT CMAKE_BUILD_TYPE STREQUAL "RelWithDebInfo")
        message(
            WARNING
            "CMAKE_BUILD_TYPE is set to '${CMAKE_BUILD_TYPE}', but 'RelWithDebInfo' is recommended."
        )
    endif()

    # Define a preprocessor macro based on the build mode
    if(
        CODSPEED_MODE STREQUAL "instrumentation"
        OR CODSPEED_MODE STREQUAL "simulation"
        OR CODSPEED_MODE STREQUAL "memory"
    )
        target_compile_definitions(codspeed PUBLIC -DCODSPEED_ANALYSIS)
    elseif(CODSPEED_MODE STREQUAL "walltime")
        target_compile_definitions(codspeed PUBLIC -DCODSPEED_WALLTIME)
    else()
        message(
            FATAL_ERROR
            "Invalid build mode: ${CODSPEED_MODE}. Use one of ${CODSPEED_MODE_ALLOWED_VALUES}."
        )
    endif()
endif()

# Use GNUInstallDirs so destinations respect CMAKE_INSTALL_PREFIX instead of a
# hardcoded absolute path.
include(GNUInstallDirs)

if(NOT DEFINED BENCHMARK_ENABLE_INSTALL)
    set(BENCHMARK_ENABLE_INSTALL ON)
endif()

if(BENCHMARK_ENABLE_INSTALL)
    install(
        DIRECTORY "${PROJECT_SOURCE_DIR}/include/" "${PROJECT_BINARY_DIR}/include/"
        DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
        FILES_MATCHING
        PATTERN "*.h"
        PATTERN "*.hpp"
    )

    install(
        TARGETS codspeed instrument_hooks
        EXPORT codspeed-targets
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    )
endif()

message(STATUS "Codspeed mode: ${CODSPEED_MODE}")

option(ENABLE_TESTS "Enable building the unit tests which depend on gtest" OFF)
if(ENABLE_TESTS)
    enable_testing()
    add_subdirectory(test)
endif()
