artoolkitX includes a user-friendly build script which builds the SDK, including the ARX library (and its dependencies), the ARXJ library, the core utilities, and optionally the examples for each platform.

The main build system uses cmake as a generator, so if you prefer to customise your build, you can manually invoke cmake and then manually build using the resulting generated project files (makefiles / Xcode projects / Visual Studio projects etc.). The examples use prebuilt project files for iOS, macOS, and Windows, and cmake to generate project files for the remaining platforms.

To build the SDK:

`cd Source && ./build.sh` _platform(s)_

where _platform(s)_ is one or more of: `android`, `ios`, `linux`, `linux-raspbian`, `macos`, `windows`.

Additionally, you can add the following parameters:
 * `--debug`: Does a debug build, rather than the default release build.
 * `examples`: Also compiles the examples for the specified platforms.