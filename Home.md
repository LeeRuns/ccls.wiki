# Current Working Install using Windows with Conan
There are multiple compilers which are designed to work with this library.  However the library requires a working version of Zlib to be made available.  Therefore the followin g

***

## 1. pull git repo recursively
The repo must be pulled recursively to get other externaal libraries like "rapidjason"
```
git clone --depth=1 --recursive https://github.com/LeeRuns/ccls  && cd ccls
```

***

## 2. Add Conan using cmake
```
echo '# Download automatically, you can also just copy the conan.cmake file \
 if(NOT EXISTS "${CMAKE_BINARY_DIR}/conan.cmake")
   message(STATUS "Downloading conan.cmake from https://github.com/conan-io/cmake-conan")
   file(DOWNLOAD "https://raw.githubusercontent.com/conan-io/cmake-conan/master/conan.cmake"
                  "${CMAKE_BINARY_DIR}/conan.cmake")
endif()
include(${CMAKE_BINARY_DIR}/conan.cmake) " >> ./CMakeLists.txt
```
***
## 3. Add Zlib using conan prebuilt binaries from conan-index 
```
echo "conan_cmake_run(REQUIRES zlib/1.2.11@ BASIC_SETUP)"
```
***
## 4.
echo "
target_link_libraries(main ${CONAN_LIBS})
'''>> ./CMakeLists.txt
```


