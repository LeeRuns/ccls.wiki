Welcome to the ccls wiki!

git clone --depth=1 --recursive https://github.com/MaskRay/ccls
cd ccls
echo '''
# Download automatically, you can also just copy the conan.cmake file
if(NOT EXISTS "${CMAKE_BINARY_DIR}/conan.cmake")
   message(STATUS "Downloading conan.cmake from https://github.com/conan-io/cmake-conan")
   file(DOWNLOAD "https://raw.githubusercontent.com/conan-io/cmake-conan/master/conan.cmake"
                  "${CMAKE_BINARY_DIR}/conan.cmake")
endif()

include(${CMAKE_BINARY_DIR}/conan.cmake)

conan_cmake_run(REQUIRES zlib/1.2.11@ BASIC_SETUP)

target_link_libraries(main ${CONAN_LIBS})
'''
