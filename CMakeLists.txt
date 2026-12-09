cmake_minimum_required(VERSION 3.16)

# Shared gateway components (board, net, comm_rs485, network_provisioning,
# gateway_onboarding, ota) live in the zmartify-edge monorepo. Override with
# -DNILAN_FIRMWARE_PLATFORM_DIR=/path if needed.
set(NILAN_FIRMWARE_PLATFORM_DIR "${CMAKE_CURRENT_LIST_DIR}/../zmartify-edge/firmware-platform" CACHE PATH
    "Zmartify shared firmware platform components")
if(NOT EXISTS "${NILAN_FIRMWARE_PLATFORM_DIR}/components")
    message(FATAL_ERROR "Shared firmware platform not found: ${NILAN_FIRMWARE_PLATFORM_DIR}")
endif()
list(APPEND EXTRA_COMPONENT_DIRS "${NILAN_FIRMWARE_PLATFORM_DIR}/components")

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(zmartify_hvac_nilan)
