cmake_minimum_required(VERSION 3.13)
project(h3lib)

FILE(GLOB CSources *.c)
FILE(GLOB HSources *.h)

add_library( h3lib

             # Sets the library as a shared library.
             SHARED

             # Provides a relative path to your source file(s).
            ${CSources}
            ${HSources})

# Google Play / 16 KB page size: ELF segment alignment (NDK r27 and lower; harmless on r28+)
if(ANDROID)
    target_link_options(h3lib PRIVATE
        "-Wl,-z,max-page-size=16384"
        "-Wl,-z,common-page-size=16384")
endif()

if ( NOT ANDROID ) 
    set_target_properties(h3lib PROPERTIES SUFFIX ".lib")
endif()
