cmake_minimum_required(VERSION 3.21)

project(secp256k1-package-integration-example LANGUAGES C)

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

add_executable(example src/ecdsa.c)
target_link_libraries(example PRIVATE libsecp256k1::secp256k1)
