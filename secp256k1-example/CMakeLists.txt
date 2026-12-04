cmake_minimum_required(VERSION 3.21)

project(secp256k1-package-integration-example LANGUAGES C)

option(SECP256K1_EXAMPLE_STATIC "Link the example against the static libsecp256k1 library." OFF)
if(SECP256K1_EXAMPLE_STATIC)
  # Must be set after the project() command, which initializes this
  # variable, shadowing any value provided on the command line.
  set(CMAKE_FIND_LIBRARY_SUFFIXES "${CMAKE_STATIC_LIBRARY_SUFFIX}")
endif()
message(STATUS "CMAKE_FIND_LIBRARY_SUFFIXES: ${CMAKE_FIND_LIBRARY_SUFFIXES}")

find_package(libsecp256k1 REQUIRED CONFIG)

message(STATUS "libsecp256k1_VERSION: ${libsecp256k1_VERSION}")
message(STATUS "libsecp256k1_DIR:     ${libsecp256k1_DIR}")
message(STATUS "libsecp256k1_CONFIG:  ${libsecp256k1_CONFIG}")

# Prints every property that is set on the given target.
function(print_target_properties target)
  execute_process(
    COMMAND ${CMAKE_COMMAND} --help-property-list
    OUTPUT_VARIABLE known_properties
    OUTPUT_STRIP_TRAILING_WHITESPACE
  )
  string(REPLACE "\n" ";" known_properties "${known_properties}")
  string(REPLACE "<LANG>" "C" known_properties "${known_properties}")

  get_target_property(configs ${target} IMPORTED_CONFIGURATIONS)
  if(NOT configs)
    set(configs "")
  endif()
  set(properties "")
  foreach(property IN LISTS known_properties)
    if(property MATCHES "<CONFIG>")
      foreach(config IN LISTS configs)
        string(REPLACE "<CONFIG>" "${config}" expanded "${property}")
        list(APPEND properties ${expanded})
      endforeach()
    elseif(NOT property MATCHES "<")
      list(APPEND properties ${property})
    endif()
  endforeach()
  list(REMOVE_DUPLICATES properties)
  # These are source file properties, which CMake nevertheless
  # reports for targets as aliases of the LOCATION property.
  list(REMOVE_ITEM properties MACOSX_PACKAGE_LOCATION VS_DEPLOYMENT_LOCATION)

  message(STATUS "Target ${target}:")
  foreach(property IN LISTS properties)
    get_property(is_set TARGET ${target} PROPERTY ${property} SET)
    if(is_set)
      get_target_property(value ${target} ${property})
      message(STATUS "  ${property}: ${value}")
    endif()
  endforeach()
endfunction()

get_directory_property(imported_targets IMPORTED_TARGETS)
message(STATUS "Imported targets: ${imported_targets}")
foreach(target IN LISTS imported_targets)
  print_target_properties(${target})
endforeach()

if(SECP256K1_EXAMPLE_STATIC)
  # The package's imported target records the full path to the shared
  # library, so it is not affected by CMAKE_FIND_LIBRARY_SUFFIXES. The
  # find_library() command is, which makes it possible to locate the static
  # library installed next to the shared one and to wrap it in a target.
  find_library(SECP256K1_STATIC_LIBRARY
    NAMES secp256k1
    HINTS "${libsecp256k1_DIR}/../.."
    REQUIRED
  )
  get_target_property(secp256k1_include_directories libsecp256k1::secp256k1 INTERFACE_INCLUDE_DIRECTORIES)
  add_library(secp256k1_static STATIC IMPORTED)
  set_target_properties(secp256k1_static PROPERTIES
    IMPORTED_LOCATION "${SECP256K1_STATIC_LIBRARY}"
    INTERFACE_INCLUDE_DIRECTORIES "${secp256k1_include_directories}"
  )
  print_target_properties(secp256k1_static)
  set(secp256k1_target secp256k1_static)
else()
  set(secp256k1_target libsecp256k1::secp256k1)
endif()

add_executable(example src/ecdsa.c)
target_link_libraries(example PRIVATE ${secp256k1_target})
