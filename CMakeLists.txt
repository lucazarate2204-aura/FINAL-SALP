cmake_minimum_required(VERSION 3.22)

# Runtime estático en Windows: el usuario no necesita instalar el VC++ Redistributable
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

project(SALP VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

FetchContent_Declare(JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.6
    GIT_SHALLOW TRUE)

# TinySoundFont: motor SoundFont (.sf2) de un solo header (licencia MIT)
FetchContent_Declare(tsf
    GIT_REPOSITORY https://github.com/schellingb/TinySoundFont.git
    GIT_TAG master
    GIT_SHALLOW TRUE
    SOURCE_SUBDIR __no_cmake__)

FetchContent_MakeAvailable(JUCE tsf)

juce_add_plugin(SALP
    COMPANY_NAME "SALP"
    PLUGIN_MANUFACTURER_CODE Salp
    PLUGIN_CODE Slp1
    FORMATS VST3
    PRODUCT_NAME "SALP"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    VST3_CATEGORIES Instrument Synth
    COPY_PLUGIN_AFTER_BUILD FALSE)

target_sources(SALP PRIVATE
    Source/PluginProcessor.cpp
    Source/PluginEditor.cpp)

target_include_directories(SALP PRIVATE ${tsf_SOURCE_DIR})

target_compile_definitions(SALP PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)

target_link_libraries(SALP
    PRIVATE
        juce::juce_audio_utils
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags)
