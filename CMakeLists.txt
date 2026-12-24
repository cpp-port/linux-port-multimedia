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
get_filename_component(default_external_root
    "${CMAKE_CURRENT_SOURCE_DIR}/../../../operating_system/external_build" ABSOLUTE)
set(EXTERNAL_BUILD_ROOT "${default_external_root}" CACHE PATH "Shared external_build root")
get_filename_component(EXTERNAL_BUILD_ROOT "${EXTERNAL_BUILD_ROOT}" ABSOLUTE)
if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(arm64|aarch64|ARM64)$")
    set(target_arch arm64)
elseif(CMAKE_SIZEOF_VOID_P EQUAL 8)
    set(target_arch x64)
else()
    set(target_arch x86)
endif()
string(TOLOWER "${CMAKE_C_COMPILER_ID}" toolchain_name)
if(NOT toolchain_name)
    set(toolchain_name linux)
endif()
set(multimedia_build_type "${CMAKE_BUILD_TYPE}")
if(NOT multimedia_build_type)
    set(multimedia_build_type Release)
endif()
set(MULTIMEDIA_SDK "" CACHE PATH "Optional shared multimedia library and header output root")
if(MULTIMEDIA_SDK)
    set(default_ffmpeg_install "${MULTIMEDIA_SDK}/ffmpeg")
    set(default_mpg123_install "${MULTIMEDIA_SDK}/mpg123")
else()
    set(default_ffmpeg_install
        "${EXTERNAL_BUILD_ROOT}/_prefix/multimedia/ffmpeg/${toolchain_name}/${target_arch}/${multimedia_build_type}")
    set(default_mpg123_install
        "${EXTERNAL_BUILD_ROOT}/_prefix/multimedia/mpg123/${toolchain_name}/${target_arch}/${multimedia_build_type}")
endif()
set(FFMPEG_INSTALL_DIR "${default_ffmpeg_install}" CACHE PATH "Installed FFmpeg prefix")
set(MPG123_INSTALL_DIR "${default_mpg123_install}" CACHE PATH "Installed mpg123 prefix")
get_filename_component(FFMPEG_INSTALL_DIR "${FFMPEG_INSTALL_DIR}" ABSOLUTE)
get_filename_component(MPG123_INSTALL_DIR "${MPG123_INSTALL_DIR}" ABSOLUTE)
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
    INSTALL_DIR "${FFMPEG_INSTALL_DIR}"
    CONFIGURE_COMMAND <SOURCE_DIR>/configure --prefix=<INSTALL_DIR> --libdir=<INSTALL_DIR>/lib
        "--cc=${CMAKE_C_COMPILER}" --enable-shared --disable-static --disable-programs
        --disable-doc --disable-autodetect --disable-x86asm --disable-avdevice --disable-avfilter
        --disable-postproc
    BUILD_COMMAND "${MULTIMEDIA_MAKE}" -j "${MULTIMEDIA_JOBS}"
    INSTALL_COMMAND "${MULTIMEDIA_MAKE}" install)

# Preserve the release timestamps so make uses the generated Autotools files.
if(POLICY CMP0135)
    set(mpg123_archive_options DOWNLOAD_EXTRACT_TIMESTAMP TRUE)
endif()
ExternalProject_Add(mpg123_build
    ${mpg123_archive_options}
    URL "${MPG123_ARCHIVE}" URL_HASH "SHA256=${mpg123_hash}"
    INSTALL_DIR "${MPG123_INSTALL_DIR}"
    CONFIGURE_COMMAND "${CMAKE_COMMAND}" -E env "CC=${CMAKE_C_COMPILER}"
        <SOURCE_DIR>/configure --prefix=<INSTALL_DIR> --libdir=<INSTALL_DIR>/lib
        --enable-shared --disable-static --disable-components --enable-libmpg123 --with-audio=dummy
    BUILD_COMMAND "${MULTIMEDIA_MAKE}" -j "${MULTIMEDIA_JOBS}"
    INSTALL_COMMAND "${MULTIMEDIA_MAKE}" install)
