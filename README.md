cmake_minimum_required(VERSION 3.22)

project(MateoStereoCompressor VERSION 1.0.0)

include(FetchContent)

FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.4
    GIT_SHALLOW TRUE
)

FetchContent_MakeAvailable(JUCE)

juce_add_plugin(MateoStereoCompressor
    COMPANY_NAME "Mateo Audio"
    BUNDLE_ID "com.mateoaudio.stereocompressor"
    PLUGIN_MANUFACTURER_CODE Mteo
    PLUGIN_CODE Mscp
    FORMATS VST3
    PRODUCT_NAME "Mateo Stereo Compressor"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
)

target_sources(MateoStereoCompressor
    PRIVATE
        Source/PluginProcessor.cpp
        Source/PluginProcessor.h
        Source/PluginEditor.cpp
        Source/PluginEditor.h
)

target_compile_features(MateoStereoCompressor PRIVATE cxx_std_17)

target_link_libraries(MateoStereoCompressor
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)

target_compile_definitions(MateoStereoCompressor
    PRIVATE
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
)
