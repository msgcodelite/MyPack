cmake_minimum_required(VERSION 3.20)

project(MyPack VERSION 1.0.0 LANGUAGES CXX)

add_executable(MyPack src/main.cpp)

target_compile_features(MyPack PRIVATE cxx_std_17)

include(GNUInstallDirs)

install(TARGETS MyPack
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

install(FILES README.md
    DESTINATION ${CMAKE_INSTALL_DATADIR}/${PROJECT_NAME}
)

set(CPACK_PACKAGE_NAME "${PROJECT_NAME}")
set(CPACK_PACKAGE_VENDOR "MyCompany")
set(CPACK_PACKAGE_VERSION "${PROJECT_VERSION}")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "A Simple C++ app packaged by CPack")

set(CPACK_PACKAGE_FILE_NAME
    "${CPACK_PACKAGE_NAME}-${CPACK_PACKAGE_VERSION}-${CMAKE_SYSTEM_NAME}"
)

set(CPACK_GENERATOR "ZIP")

include(CPack)