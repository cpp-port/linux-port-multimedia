cmake_minimum_required(VERSION 3.17)
project(linux-port-multimedia LANGUAGES C)

if(NOT CMAKE_SYSTEM_NAME STREQUAL "Linux" OR CMAKE_CROSSCOMPILING)
    message(FATAL_ERROR "Build the multimedia SDK inside the target Linux environment.")
endif()

include(ExternalProject)
if(POLICY CMP0135)
    cmake_policy(SET CMP0135 NEW)
endif()
find_program(MULTIMEDIA_MAKE NAMES gmake make REQUIRED)
set(MULTIMEDIA_JOBS 4 CACHE STRING "Parallel jobs per multimedia library")
set(MULTIMEDIA_SDK "${CMAKE_CURRENT_BINARY_DIR}/sdk" CACHE PATH "Multimedia library and header output")
set(FFMPEG_ARCHIVE "https://ffmpeg.org/releases/ffmpeg-6.1.6.tar.xz" CACHE STRING "FFmpeg release archive")
set(MPG123_ARCHIVE "https://www.mpg123.de/download/mpg123-1.32.9.tar.bz2" CACHE STRING "mpg123 release archive")

# Use the release hashes from the pinned cpp-port formulas.
function(formula_hash package version output)
    file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/${package}/CMakeLists.txt" pin
        REGEX "^set\\(hash_${version} [0-9a-f]+\\)$")
    if(NOT pin MATCHES " ([0-9a-f]+)\\)$")
        message(FATAL_ERROR "Missing ${package} ${version} archive hash in the pinned formula")
    endif()
    set(${output} "${CMAKE_MATCH_1}" PARENT_SCOPE)
endfunction()

formula_hash(ffmpeg 6.1.6 ffmpeg_hash)
formula_hash(mpg123 1.32.9 mpg123_hash)
ExternalProject_Add(ffmpeg_build
    URL "${FFMPEG_ARCHIVE}" URL_HASH "SHA256=${ffmpeg_hash}"
    INSTALL_DIR "${MULTIMEDIA_SDK}/ffmpeg"
    CONFIGURE_COMMAND <SOURCE_DIR>/configure --prefix=<INSTALL_DIR> --libdir=<INSTALL_DIR>/lib
        "--cc=${CMAKE_C_COMPILER}" --enable-shared --disable-static --disable-programs
        --disable-doc --disable-autodetect --disable-x86asm --disable-avdevice --disable-avfilter
        --disable-postproc
    BUILD_COMMAND "${MULTIMEDIA_MAKE}" -j "${MULTIMEDIA_JOBS}"
    INSTALL_COMMAND "${MULTIMEDIA_MAKE}" install)

ExternalProject_Add(mpg123_build
    URL "${MPG123_ARCHIVE}" URL_HASH "SHA256=${mpg123_hash}"
    INSTALL_DIR "${MULTIMEDIA_SDK}/mpg123"
    CONFIGURE_COMMAND "${CMAKE_COMMAND}" -E env "CC=${CMAKE_C_COMPILER}"
        <SOURCE_DIR>/configure --prefix=<INSTALL_DIR> --libdir=<INSTALL_DIR>/lib
        --enable-shared --disable-static --disable-components --enable-libmpg123 --with-audio=dummy
    BUILD_COMMAND "${MULTIMEDIA_MAKE}" -j "${MULTIMEDIA_JOBS}"
    INSTALL_COMMAND "${MULTIMEDIA_MAKE}" install)
