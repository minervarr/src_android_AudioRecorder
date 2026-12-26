cmake_minimum_required(VERSION 3.22.1)
project(recorder_core)

# ---- Libraries bundled as submodules of this repository: src_VkCanvasLbLaw (it nests src_VulkanFontEngine).
# Override with -DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=...
get_filename_component(PLATFORM_REPO "${CMAKE_CURRENT_LIST_DIR}/../../../.." ABSOLUTE)
set(VK_CANVAS_DIR   "${PLATFORM_REPO}/src_VkCanvasLbLaw" CACHE PATH "src_VkCanvasLbLaw submodule")
set(FONT_ENGINE_DIR "${VK_CANVAS_DIR}/src_VulkanFontEngine" CACHE PATH "src_VulkanFontEngine (nested in the canvas)")

# The essential code is the submodule src_AudioRecorder, which bundles src_AudioEngine.
set(REPO ${PLATFORM_REPO}/src_AudioRecorder)
set(AE_ROOT ${REPO}/src_AudioEngine)
set(APP_SHELL_DIR ${VK_CANVAS_DIR}/app_shell)   # part of the framework now

set(APP_SHELL_APP_NAME "audio_recorder" CACHE STRING "" FORCE)
set(APP_SHELL_WINDOW_TITLE "Audio Recorder" CACHE STRING "" FORCE)
set(APP_SHELL_APP_ID "audio_recorder" CACHE STRING "" FORCE)

set(NATIVE_APP_GLUE ${ANDROID_NDK}/sources/android/native_app_glue)
set(APP_SHELL_NATIVE_APP_GLUE_DIR ${NATIVE_APP_GLUE} CACHE PATH "" FORCE)

set(AUDIO_ENGINE_BUILD_DECODERS ON CACHE BOOL "" FORCE)
add_subdirectory(${AE_ROOT} ${CMAKE_BINARY_DIR}/audio_engine)

add_subdirectory(${VK_CANVAS_DIR} ${CMAKE_BINARY_DIR}/vk_canvas_core)
add_subdirectory(${APP_SHELL_DIR} ${CMAKE_BINARY_DIR}/app_shell)
# The Android glue (platform window/surface, app_shell Host) is this repository's own working copy, glue/
# (copied from test_VkCanvasLbLaw/glue/android; recipe in doc_VkCanvasLbLaw/recipes/RECIPE_ANDROID.tex).
set(GLUE ${PLATFORM_REPO}/glue)
add_subdirectory(${GLUE}/app_shell ${CMAKE_BINARY_DIR}/app_shell_android)

if(NOT VCE_SLANGC)
    find_program(VCE_SLANGC slangc HINTS /opt/shader-slang/bin /opt/shader-slang-bin/bin)
endif()
set(SHADER_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../assets/shaders)
include(${VK_CANVAS_DIR}/cmake/VceShaders.cmake)
vce_compile_slang(recorder_shaders_font ${SHADER_DIR} ${FONT_ENGINE_DIR}/shaders_src
    text_vert text_frag)
# tiling and coverage are compute shaders with no [shader(...)] attribute, so
# slangc needs the stage named explicitly (E38007 otherwise).
vce_compile_slang_stage(recorder_shaders_compute ${SHADER_DIR} ${VK_CANVAS_DIR}/shaders_src
    compute tiling coverage)
vce_compile_slang(recorder_shaders_canvas ${SHADER_DIR} ${VK_CANVAS_DIR}/shaders_src
    composite_vert composite_frag
    overlay_vert overlay_frag image_vert image_frag shape_vert shape_frag)

# ui_metrics.hh includes this from the build tree. The number is font geometry
# measured on the host; the NDK build copies a checked-in result.
file(MAKE_DIRECTORY ${CMAKE_BINARY_DIR}/generated)
configure_file(${REPO}/gui/ui_min_text_size.gen.h
               ${CMAKE_BINARY_DIR}/generated/ui_min_text_size.gen.h COPYONLY)

add_library(recorder_core SHARED
    ${REPO}/src/session.cc
    ${REPO}/src/multi.cc
    ${AE_ROOT}/backends/aaudio/aaudio_source.cpp
    ${AE_ROOT}/backends/aaudio/aaudio_sink.cpp
    ${REPO}/gui/recorder_view.cc
    ${CMAKE_CURRENT_SOURCE_DIR}/bridge.cc
    ${CMAKE_CURRENT_SOURCE_DIR}/android_main.cc
    ${NATIVE_APP_GLUE}/android_native_app_glue.c
    ${GLUE}/android_platform.cc)

target_include_directories(recorder_core PRIVATE
    ${REPO}/src
    ${REPO}/gui
    ${AE_ROOT}/backends/aaudio
    ${AE_ROOT}/backends/flac
    ${AE_ROOT}/include
    ${NATIVE_APP_GLUE}
    ${CMAKE_BINARY_DIR}/generated
    ${GLUE})

target_compile_features(recorder_core PRIVATE cxx_std_17)
target_link_libraries(recorder_core PRIVATE
    ae_usb aaudio log android vulkan
    app_shell_android vk_canvas_engine vk_canvas_text)

if(TARGET ae_flac)
    target_link_libraries(recorder_core PRIVATE ae_flac)
    target_compile_definitions(recorder_core PRIVATE RECORDER_HAVE_FLAC=1)
endif()

add_dependencies(recorder_core recorder_shaders_font recorder_shaders_compute recorder_shaders_canvas)

# NativeActivity looks this symbol up by name. Nothing in the app calls it,
# so the linker would otherwise drop the glue.
target_link_options(recorder_core PRIVATE -u ANativeActivity_onCreate)
