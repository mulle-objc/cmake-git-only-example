#
# FetchContent consumer.
#
#   cmake -S . -B kitchen -DCMAKE_BUILD_TYPE=Release \
#         -DCMAKE_C_COMPILER=mulle-clang
#
# cmake clones the dependencies from GitHub at configure time with
# FetchContent and keeps them in the stash/ directory next to this file. There
# is no .gitmodules and no recorded commit: GIT_TAG master means master. The
# cost is that a build needs network access. Delete stash/ (or configure
# --fresh) to move to a newer master.
#


cmake_minimum_required( VERSION 3.30...99.99)

# The project and its executable are named after the repository directory,
# which is this one.
get_filename_component( PROJECT_DIR "${CMAKE_CURRENT_SOURCE_DIR}" REALPATH)
get_filename_component( PROJECT_NAME "${PROJECT_DIR}" NAME)
project( "${PROJECT_NAME}" VERSION 0.1.0 LANGUAGES C)


# Keep the fetched sources in stash/ at the repository root, independent of
# the build directory. This has to be set before include( FetchContent), which
# declares the same cache variable. -DFETCHCONTENT_SOURCE_DIR_<NAME>=<dir>
# overrides a clone with a local checkout.
set( FETCHCONTENT_BASE_DIR "${PROJECT_DIR}/stash" CACHE PATH "where FetchContent stores dependency checkouts")

include( FetchContent)

set( DEPENDENCY_TAG "master" CACHE STRING "branch or tag to fetch the dependencies from")


# The MULLE_TRANSITIVE_* switches below have to be set before the dependency
# add_subdirectory() calls (FetchContent makes those), because each dependency
# reads them while it configures itself. All three on is transitive.
set( MULLE_TRANSITIVE_LINK_LIBRARIES ON)
set( MULLE_TRANSITIVE_SOURCE_INCLUDE   ON)
set( MULLE_TRANSITIVE_LINKER_FLAGS     ON)


# Compiler settings. Dependencies and this project compile with the same flags,
# taken from mulle's CompilerFlagsObjC.cmake. -fobjc-tao changes the
# object-header layout and must match the runtime we link against.
option( OBJC_TAO_DEBUG_DISABLED
        "Disable Objective-C TAO for debug builds"
        OFF)

string( TOUPPER "${CMAKE_BUILD_TYPE}" TMP_CONFIGURATION_NAME)
if( TMP_CONFIGURATION_NAME STREQUAL "DEBUG")
   if( NOT OBJC_TAO_DEBUG_DISABLED)
      add_definitions( "-fobjc-tao")
   endif()
else()
   add_definitions( "-DNS_BLOCK_ASSERTIONS")
endif()

# Switches the mulle projects would otherwise take from the cmake command line.
# Cache variables, so -D can still override them.
set( MULLE_OBJC_DEBUG_SUPPORT OFF CACHE BOOL "mulle-objc debug support")
set( CREATE_OBJC_DEPS_INC     OFF CACHE BOOL "create objc-deps.inc")

# Nested add_subdirectory() projects must not each create the same IDE helper
# targets (mulle_sde_reflect, mulle_sde_clean_all, and friends).
set( IDE_SUPPORT OFF CACHE BOOL "Disable mulle-sde IDE helper targets")


# Dependencies, in dependency order. FetchContent_MakeAvailable() clones (or
# reuses) the source under stash/ and calls add_subdirectory() on it, so each
# root is again declared directly after the dependency that owns it.
FetchContent_Declare( mulle-core
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( mulle-core)
include_directories( SYSTEM "${mulle-core_SOURCE_DIR}/src")
if( WIN32)
   # mulle-dlfcn.h includes <dlfcn.h> on Windows. mulle-core keeps that header
   # in dlfcn-win32/, which is beside its source include root rather than in it.
   include_directories( SYSTEM "${mulle-core_SOURCE_DIR}/dlfcn-win32")
endif()

FetchContent_Declare( mulle-core-all-load
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core-all-load.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( mulle-core-all-load)
include_directories( SYSTEM "${mulle-core-all-load_SOURCE_DIR}/src")

FetchContent_Declare( mulle-objc-runtime
   GIT_REPOSITORY https://github.com/mulle-objc/mulle-objc-runtime.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( mulle-objc-runtime)

# MulleObjC is the first layer that includes a flattened library (the runtime),
# so the shared root is needed from here on.
include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

FetchContent_Declare( MulleObjC
   GIT_REPOSITORY https://github.com/mulle-objc/MulleObjC.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( MulleObjC)

FetchContent_Declare( MulleFoundationBase
   GIT_REPOSITORY https://github.com/MulleFoundation/MulleFoundationBase.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( MulleFoundationBase)
include_directories( SYSTEM "${MulleFoundationBase_SOURCE_DIR}/src")

FetchContent_Declare( MulleFoundation
   GIT_REPOSITORY https://github.com/MulleFoundation/MulleFoundation.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( MulleFoundation)
include_directories( SYSTEM "${MulleFoundation_SOURCE_DIR}/src")

FetchContent_Declare( MulleFoundation-startup
   GIT_REPOSITORY https://github.com/MulleFoundation/MulleFoundation-startup.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( MulleFoundation-startup)

# MulleWebFoundation compiles against expat and zlib headers. Prefer system or
# user-provided packages (CMAKE_PREFIX_PATH, EXPAT_LIBRARY, ZLIB_LIBRARY); if
# they are not available, fetch and build pinned static copies.
find_package( EXPAT QUIET)
find_package( ZLIB QUIET)

if( EXPAT_FOUND)
   set( WEB_EXPAT_TARGET EXPAT::EXPAT)
   set( WEB_EXPAT_STATIC "${EXPAT_USE_STATIC_LIBS}")
else()
   FetchContent_Declare( expat
      GIT_REPOSITORY https://github.com/libexpat/libexpat.git
      GIT_TAG        "R_2_7_4"
      GIT_SHALLOW    TRUE
      SOURCE_SUBDIR  expat
      EXCLUDE_FROM_ALL)
   set( EXPAT_BUILD_TOOLS    OFF CACHE BOOL "" FORCE)
   set( EXPAT_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
   set( EXPAT_BUILD_TESTS    OFF CACHE BOOL "" FORCE)
   set( EXPAT_BUILD_DOCS     OFF CACHE BOOL "" FORCE)
   set( EXPAT_BUILD_FUZZERS  OFF CACHE BOOL "" FORCE)
   set( EXPAT_SHARED_LIBS    OFF CACHE BOOL "" FORCE)
   FetchContent_MakeAvailable( expat)
   # MulleWebFoundation's dependency probe looks for a target called expat.
   # Wrap the fetched build target in an imported interface target so
   # MulleWebFoundation's install(EXPORT) does not try to export it.
   add_library( WEB_EXPAT INTERFACE IMPORTED GLOBAL)
   set_target_properties( WEB_EXPAT PROPERTIES
      INTERFACE_INCLUDE_DIRECTORIES "${expat_SOURCE_DIR}/expat/lib;${expat_BINARY_DIR}"
      INTERFACE_LINK_LIBRARIES "$<BUILD_INTERFACE:expat>"
   )
   set( EXPAT_LIBRARY WEB_EXPAT)
   set( EXPAT_INCLUDE_DIRS "${expat_SOURCE_DIR}/expat/lib" "${expat_BINARY_DIR}")
   set( WEB_EXPAT_TARGET WEB_EXPAT)
   set( WEB_EXPAT_STATIC ON)
endif()

if( ZLIB_FOUND)
   set( WEB_ZLIB_TARGET ZLIB::ZLIB)
else()
   FetchContent_Declare( zlib
      GIT_REPOSITORY https://github.com/madler/zlib.git
      GIT_TAG        "v1.3.1"
      GIT_SHALLOW    TRUE
      EXCLUDE_FROM_ALL)
   set( ZLIB_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
   FetchContent_MakeAvailable( zlib)
   # MulleWebFoundation's dependency probe looks for a target called z, so it
   # has to be told which zlib target to use (same wrapper as for expat).
   add_library( WEB_ZLIB INTERFACE IMPORTED GLOBAL)
   set_target_properties( WEB_ZLIB PROPERTIES
      INTERFACE_INCLUDE_DIRECTORIES "${zlib_SOURCE_DIR};${zlib_BINARY_DIR}"
      INTERFACE_LINK_LIBRARIES "$<BUILD_INTERFACE:zlibstatic>"
   )
   set( ZLIB_LIBRARY WEB_ZLIB)
   set( ZLIB_INCLUDE_DIRS "${zlib_SOURCE_DIR}" "${zlib_BINARY_DIR}")
   set( WEB_ZLIB_TARGET WEB_ZLIB)
endif()

include_directories( SYSTEM ${EXPAT_INCLUDE_DIRS} ${ZLIB_INCLUDE_DIRS})
if( WIN32 AND WEB_EXPAT_STATIC)
   # MulleWebFoundation does not link EXPAT::EXPAT while compiling, so
   # FindEXPAT's XML_STATIC usage requirement does not reach its sources.
   add_compile_definitions( XML_STATIC)
endif()

FetchContent_Declare( MulleWebFoundation
   GIT_REPOSITORY https://github.com/MulleWeb/MulleWebFoundation.git
   GIT_TAG        "${DEPENDENCY_TAG}")
FetchContent_MakeAvailable( MulleWebFoundation)
include_directories( SYSTEM "${MulleWebFoundation_SOURCE_DIR}/src")


# Executable, named after the repository directory.
set( CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}")

set( EXECUTABLE_NAME "${PROJECT_NAME}")
add_executable( "${EXECUTABLE_NAME}" "${PROJECT_DIR}/src/main.m")


# Only what src/main.m uses directly; the rest arrives through the link.
target_link_libraries( "${EXECUTABLE_NAME}"
   "$<LINK_LIBRARY:WHOLE_ARCHIVE,MulleWebFoundation>"
   "$<LINK_LIBRARY:WHOLE_ARCHIVE,MulleFoundation-startup>"
   ${WEB_EXPAT_TARGET}
   ${WEB_ZLIB_TARGET}
)

# No explicit libm here: the libraries re-export their system libraries
# (libm among them) to a transitive consumer.


# Keep the registration/init symbols visible for the runtime's dynamic lookup
# (stacktrace symbolication, loadinfo). MSVC's link.exe does not understand
# GNU's --export-all-symbols, so name the symbols explicitly there.
if( WIN32 AND MSVC)
   target_link_options( "${EXECUTABLE_NAME}" PRIVATE
      "/EXPORT:__register_mulle_objc_universe"
      "/EXPORT:_mulle_atinit"
      "/EXPORT:_mulle_atexit"
   )
elseif( WIN32)
   target_link_options( "${EXECUTABLE_NAME}" PRIVATE "SHELL:LINKER:--export-all-symbols")
elseif( APPLE)
   # Apple's ld exports specific symbols rather than everything.
   target_link_options( "${EXECUTABLE_NAME}" PRIVATE
      "SHELL:LINKER:-exported_symbol,___register_mulle_objc_universe"
      "SHELL:LINKER:-exported_symbol,__mulle_atinit"
      "SHELL:LINKER:-exported_symbol,__mulle_atexit"
   )
else() # other UNIX
   target_link_options( "${EXECUTABLE_NAME}" PRIVATE "SHELL:LINKER:--export-dynamic")
endif()
