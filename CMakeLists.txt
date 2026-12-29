cmake_minimum_required(VERSION 3.22)
project(StutterLab VERSION 1.0.0 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
FetchContent_Declare(JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.4
    GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(JUCE)

juce_add_plugin(VocalStutterReverse
    EDITOR_WANTS_KEYBOARD_FOCUS TRUE
    COMPANY_NAME "Lesso Beats"
    PLUGIN_MANUFACTURER_CODE Egbu
    PLUGIN_CODE Vstr
    FORMATS VST3
    PRODUCT_NAME "Vocal Stutter Reverse"
    NEEDS_MIDI_INPUT TRUE
    VST3_CATEGORIES Fx
    COPY_PLUGIN_AFTER_BUILD FALSE)

target_sources(VocalStutterReverse PRIVATE Source/PluginProcessor.cpp)
target_compile_definitions(VocalStutterReverse PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)
target_link_libraries(VocalStutterReverse
    PRIVATE juce::juce_audio_utils juce::juce_cryptography
    PUBLIC juce::juce_recommended_config_flags juce::juce_recommended_warning_flags)
