# Requirements
* [CMake](https://cmake.org/) 3.23 - 3.27
* If you want to avoid building dependencies yourself, you can use [vcpkg](https://learn.microsoft.com/en-us/vcpkg/get_started/overview).

# Dependencies
Versions requirements are visible in the CMakeLists.txt

* [Boost](https://www.boost.org/)
* [glfw3](https://www.glfw.org/)
* [readerwriterqueue](https://github.com/cameron314/readerwriterqueue)

* [nlohmann_json](https://json.nlohmann.me/)
* [tomlplusplus](https://marzer.github.io/tomlplusplus/)
* [CLI11](https://github.com/CLIUtils/CLI11)
* [OpenCV](https://opencv.org/)

## Optional dependencies
* Metavision/[OpenEB](https://github.com/prophesee-ai/openeb): If you want to use the recording, viewing part of the program or want to record with a Prophesee event camera.
When building with Metavision, you'll also need to point CMake to the OpenCV supplied with Metavision.
* [Pylon](https://www.baslerweb.com/en/software/pylon/): If you want to record with Basler's camera's, only tested on a RGB camera.