name: Build Mateo Delay

on:
  push:
  workflow_dispatch:

jobs:
  build-windows:
    runs-on: windows-latest

    steps:
      - name: Pobierz projekt
        uses: actions/checkout@v4

      - name: Zainstaluj JUCE
        run: |
          git clone --depth 1 https://github.com/juce-framework/JUCE.git external/JUCE

      - name: Konfiguruj CMake
        run: cmake -B build -S . -G "Visual Studio 17 2022" -A x64

      - name: Kompiluj VST3
        run: cmake --build build --config Release --parallel

      - name: Sprawdź plik VST3
        shell: pwsh
        run: |
          Get-ChildItem -Path build -Filter *.vst3 -Recurse

      - name: Spakuj plugin
        shell: pwsh
        run: |
          New-Item -ItemType Directory -Force -Path artifact
          Copy-Item "build/*_artefacts/Release/VST3/*.vst3" "artifact/" -Recurse

      - name: Udostępnij plugin
        uses: actions/upload-artifact@v4
        with:
          name: Mateo-Delay-Windows-x64
          path: artifact
