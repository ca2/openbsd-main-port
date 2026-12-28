cmake_minimum_required(VERSION 3.16)
project(port LANGUAGES C CXX)

if(INCLUDE_AUDIO)
    add_subdirectory(base/id3lib)
endif()

if(INCLUDE_UNAC)
    add_subdirectory(base/unac)
endif()

if(DESKTOP_AMBIENT AND INCLUDE_GPU)
    if(OPENBSD_BASELINE_BUILD)
        # Build the shared loader sources against Xenocara. The KTX recipe
        # downloads a Linux/Windows SDK and cannot be used with this sysroot.
        add_library(glad STATIC graphics3d/glad/src/glad.c graphics3d/glad/src/glad_egl.c)
        set_target_properties(glad PROPERTIES POSITION_INDEPENDENT_CODE ON)
        target_include_directories(glad PUBLIC graphics3d/glad/include)
        target_include_directories(glad SYSTEM PUBLIC "${CMAKE_SYSROOT}/usr/X11R6/include")
        target_link_directories(glad PUBLIC "${CMAKE_SYSROOT}/usr/X11R6/lib")
        target_link_libraries(glad PUBLIC EGL)
        add_library(static_glad ALIAS glad)
    else()
        add_subdirectory(graphics3d/glad)
    endif()
endif()

if(USE_PORT_FREEIMAGE)
    add_subdirectory(imaging)
endif()

if(INCLUDE_REDSHIFT)
    add_subdirectory(user-generation1/redshift)
endif()
