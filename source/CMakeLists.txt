# CMake file for generating the splashkit core library

cmake_minimum_required(VERSION 3.10)
project(SplashKit)
include(ExternalProject)
include(GNUInstallDirs)

# Detect Windows and flag MSYS
if (WIN32 OR MSYS OR MINGW)
    set(PATH_SUFFIX "win64")
    SET(MSYS "true")

    string(COMPARE EQUAL "UCRT64" "$ENV{MSYSTEM}" UCRT64)
    string(COMPARE EQUAL "MINGW64" "$ENV{MSYSTEM}" MINGW64)
    string(COMPARE EQUAL "CLANGARM64" "$ENV{MSYSTEM}" CLANGARM64)

    set(SK_WINDOWS_ARM64 FALSE)

    if (${UCRT64})
        message("Using ucrt64")
        set(PATH_SUFFIX "win64")
        set(MSYS2_PATH_PART "ucrt64")
    elseif (${MINGW64})
        message("Using mingw64")
        set(PATH_SUFFIX "win64")
        set(MSYS2_PATH_PART "mingw64")
    elseif (${CLANGARM64})
        message("Using clangarm64")
        set(PATH_SUFFIX "win64")
        set(MSYS2_PATH_PART "clangarm64")
        set(SK_WINDOWS_ARM64 TRUE)
    else ( )
        message(SEND_ERROR "Failed to detect windows architecture")
        return ()
    endif()
elseif (APPLE)
    set(PATH_SUFFIX "macos")
else()
    set(PATH_SUFFIX "linux")

    # Detect if the platform is Raspberry Pi
    set(RASPBERRY_PI FALSE)
    set(RASPBERRY_PI_5 FALSE)

    # Method 1: Check for Raspberry Pi specific file
    if(EXISTS "/proc/device-tree/model")
        file(READ "/proc/device-tree/model" DEVICE_MODEL)
        if(DEVICE_MODEL MATCHES "Raspberry Pi")
            set(RASPBERRY_PI TRUE)
            # Check if using Pi 5 (to use Wiring Pi)
            if(DEVICE_MODEL MATCHES "Raspberry Pi 5")
                set(RASPBERRY_PI_5 TRUE)
            endif()
        endif()
    endif()

    # Method 2: Check for ARM architecture and Broadcom chip
    if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(arm|aarch64)")
        if(EXISTS "/proc/cpuinfo")
            file(READ "/proc/cpuinfo" CPU_INFO)
            if(CPU_INFO MATCHES "BCM[0-9]+")
                set(RASPBERRY_PI TRUE)
                # Check if using Pi 5 (to use Wiring Pi)
                if(CPU_INFO MATCHES "BCM2712")
                    set(RASPBERRY_PI_5 TRUE)
                endif()
            endif()
        endif()
    endif()

    # Use WiringPi for Raspberry Pi 5 (limited functionality)
    if(RASPBERRY_PI_5)
        message("-- Raspberry Pi Detected")

        # RASPBERRY PI SETUP
        # Locate WiringPi libraries
        find_path(WIRINGPI_INCLUDE_DIR NAMES wiringPi.h HINTS /usr/include /usr/local/include)
        find_library(WIRINGPI_LIBRARY NAMES wiringPi libwiringPi.so HINTS /usr/lib /usr/local/lib)

        if(WIRINGPI_LIBRARY AND WIRINGPI_INCLUDE_DIR)
            message("-- WiringPi library found: ${WIRINGPI_LIBRARY}")
            set(WIRINGPI_LIBS ${WIRINGPI_LIBRARY})
            include_directories(${WIRINGPI_INCLUDE_DIR})
            add_definitions(-DRASPBERRY_PI)
            add_definitions(-DRASPBERRY_PI_5)
            set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pthread")
        else()
            message(WARNING "-- WiringPi library NOT found. Some features may be unavailable.")
        endif()
    
    # Use pigpio for Raspberry Pi 4 and below
    elseif(RASPBERRY_PI)
        message("-- Raspberry Pi Detected")

        # RASPBERRY PI SETUP
        # Locate Pigpio library
        find_path(PIGPIOD_INCLUDE_DIR NAMES pigpiod_if2.h PATHS "/usr/include")
        find_library(PIGPIOD_IF2_LIB NAMES pigpiod_if2 HINTS "/usr/lib")
        find_library(PIGPIO_LIB NAMES pigpio HINTS "/usr/lib")

        # Handle Pigpio library finding
        include(FindPackageHandleStandardArgs)
        find_package_handle_standard_args(PIGPIO DEFAULT_MSG PIGPIOD_INCLUDE_DIR PIGPIOD_IF2_LIB PIGPIO_LIB)

        if(PIGPIO_FOUND)
            message("-- Pigpio libraries found")
            include_directories(${PIGPIOD_INCLUDE_DIR})
            add_definitions(-DRASPBERRY_PI)
        else()
            message(WARNING "-- Pigpio libraries NOT found. Some features may be unavailable.")
        endif()
    endif()
endif()

# SK Directories relative to cmake project
set(SKM_ROOT "..")
get_filename_component(SKM_ROOT ${SKM_ROOT} ABSOLUTE) # Convert root to absolute path

# SK_SRC is the source folder
set(SK_SRC "${SKM_ROOT}/source")
# SK_LIB for the output library location
set(SK_LIB "${SKM_ROOT}/lib/${PATH_SUFFIX}")
set(SK_DEPLOY_ROOT "${SK_LIB}")
# SK_GPP for the g++ adapter files
set(SK_GPP "${SKM_ROOT}/g++")

# Setup requirements using PkgConfig
find_package(PkgConfig REQUIRED)
pkg_check_modules(SPLASHKIT_REQUIRED_LIBS REQUIRED sdl2 SDL2_ttf SDL2_image SDL2_net SDL2_mixer SDL2_gfx libpng libcurl)

if (MSYS)
    add_definitions(-DWINDOWS)
endif()

# Setup include paths
include_directories("${SK_SRC}/include")
include_directories("${SK_SRC}/llama.cpp/include")
include_directories("${SK_SRC}/llama.cpp/ggml/include")
include_directories("${SK_GPP}/include")
include_directories(${SPLASHKIT_REQUIRED_LIBS_INCLUDE_DIRS})

# WINDOWS ONLY DIRECTORY INCLUDES
if (MSYS)
    include_directories("/${MSYS2_PATH_PART}/include")
    include_directories("/${MSYS2_PATH_PART}/include/libpng16")
    include_directories("${SK_LIB}/win_inc")
endif()

# FLAGS
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++20 -fPIC")

# MACRO DEFINITIONS #
add_definitions(-DELPP_THREAD_SAFE)

#### END SETUP ####

# SOURCE FILES
file(GLOB C_SOURCE_FILES
"${SK_SRC}/*.c"
)

# SOURCE FILES
file(GLOB SOURCE_FILES
    "${SK_SRC}/*.cpp"
    "${SK_SRC}/easylogging++.cc"
)

# Filter out directory
list(FILTER SOURCE_FILES EXCLUDE REGEX ".*llama\\.cpp$")

# Adapter SOURCE
file(GLOB SPLASHKITCPP_SOURCE_FILES
  "${SK_GPP}/src/*.cpp"
)

#### llama sub project ####

set(LLAMA_EXTRA_CMAKE_ARGS "")
if (SK_WINDOWS_ARM64)
    # MinGW/CLANGARM64 headers may map POSIX getenv/getenv to the Unicode
    # _wgetenv variant when UNICODE is enabled. Keep llama.cpp in ANSI mode.
    list(APPEND LLAMA_EXTRA_CMAKE_ARGS
        "-DCMAKE_CXX_FLAGS=-UUNICODE -U_UNICODE -include cstdlib"
        "-DCMAKE_C_FLAGS=-UUNICODE -U_UNICODE"
    )
    message("Applying ARM64-only llama.cpp compiler compatibility flags")
endif()

ExternalProject_Add(
        llama_ext
        SOURCE_DIR "${SK_SRC}/llama.cpp"
        CMAKE_ARGS
            -DLLAMA_BUILD_TESTS=OFF
            -DLLAMA_BUILD_TOOLS=OFF
            -DLLAMA_BUILD_EXAMPLES=OFF
            -DLLAMA_BUILD_SERVER=OFF
            -DGGML_BLAS=OFF
            -DGGML_METAL=OFF
            -DGGML_VULKAN=OFF
            -DBUILD_SHARED_LIBS=OFF
            -DLLAMA_BUILD_COMMON=OFF
            -DLLAMA_TOOLS_INSTALL=OFF
            -DCMAKE_BUILD_TYPE=Release
            -DCMAKE_POSITION_INDEPENDENT_CODE=ON
            -DGGML_STATIC=ON
            -DGGML_OPENMP=OFF
            -DCMAKE_INSTALL_PREFIX=<INSTALL_DIR>
            ${LLAMA_EXTRA_CMAKE_ARGS}
    )

    ExternalProject_Get_Property(llama_ext INSTALL_DIR)

    foreach(lib llama ggml ggml-cpu ggml-base)
        add_library(${lib} STATIC IMPORTED GLOBAL)
        if (MSYS AND NOT "${lib}" STREQUAL "llama") # llama still ends up as libllama.a on Windows, unsure why
            set_target_properties(${lib} PROPERTIES
                IMPORTED_LOCATION
                    ${INSTALL_DIR}/lib/${lib}.a # no lib prefix
            )
        else()
            set_target_properties(${lib} PROPERTIES
                IMPORTED_LOCATION
                    ${INSTALL_DIR}/${CMAKE_INSTALL_LIBDIR}/lib${lib}.a # lib prefix
            )
        endif()
        add_dependencies(${lib} llama_ext)
    endforeach()

    set(LLAMA_LIB_FLAGS llama ggml ggml-cpu ggml-base)

#### SplashKit SHARED LIBRARY ####
add_library(SplashKit SHARED ${SOURCE_FILES} ${C_SOURCE_FILES} ${SPLASHKITCPP_SOURCE_FILES})

# The following was added by Copilot for issue with windows build cause by llama library duplicates.
# Allow duplicate std::regex internals on MSYS/MinGW when linking the shared DLL
if (MSYS)
    target_link_options(SplashKit PRIVATE "-Wl,--allow-multiple-definition")
endif()

# Link libraries based on platform
if(RASPBERRY_PI_5 AND WIRINGPI_LIBRARY AND WIRINGPI_INCLUDE_DIR)
    target_link_libraries(SplashKit ${SPLASHKIT_REQUIRED_LIBS_LDFLAGS} ${WIRINGPI_LIBS} ${LLAMA_LIB_FLAGS})
elseif (RASPBERRY_PI AND PIGPIO_FOUND)
    target_link_libraries(SplashKit ${SPLASHKIT_REQUIRED_LIBS_LDFLAGS} ${PIGPIOD_IF2_LIB} ${LLAMA_LIB_FLAGS})
else()
    target_link_libraries(SplashKit ${SPLASHKIT_REQUIRED_LIBS_LDFLAGS} ${LLAMA_LIB_FLAGS})
endif()

if (APPLE)
    target_link_libraries(SplashKit "-framework CoreFoundation")
    find_library(ACCELERATE_LIB Accelerate)
    if(ACCELERATE_LIB)
        target_link_libraries(SplashKit ${ACCELERATE_LIB})
    endif()
elseif (MSYS)
    target_link_libraries(SplashKit wsock32 ws2_32 pthread)
    set_target_properties(SplashKit PROPERTIES PREFIX "")
endif()

install(TARGETS SplashKit DESTINATION ${SK_DEPLOY_ROOT})
