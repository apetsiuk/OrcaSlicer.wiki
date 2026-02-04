The original build instructions located here: [**How to build OrcaSlicer**](https://github.com/OrcaSlicer/OrcaSlicer/wiki/How-to-build).

```bash
# Open as application:
open build/arm64/OrcaSlicer/OrcaSlicer.app
open build/src/OrcaSlicer.app
# Open the Xcode project:
open build/arm64/OrcaSlicer.xcodeproj
open xcode_build/OrcaSlicer.xcodeproj
```

If CMAKE is not visible, may be helpful: [1](https://github.com/OrcaSlicer/OrcaSlicer/issues/4920).


## Alternative Build Guide for macOS (Apple Silicon) 

Sometimes the original instructions may not work on Apple Silicon. 

#### 1. Prerequisites
Ensure you have the full **Xcode** app installed (not just Command Line Tools) and **Homebrew**.

```bash
# 1. Install required system tools
brew install cmake git gettext xz zstd

# 2. Ensure the full Xcode toolchain is active
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

#### 2. Build Dependencies
The dependencies must be built first. We force the architecture to arm64 and provide explicit paths for libraries that Homebrew might hide.

```bash
# Clone the repository (if not already done)
git clone https://github.com/apetsiuk/OrcaSlicer.git
cd OrcaSlicer/deps

# Create build directory
mkdir build && cd build

# Configure dependencies
# We use -DDESTDIR to define a clear installation prefix
cmake .. -DDESTDIR=$PWD/OrcaSlicer_dep \
         -DCMAKE_OSX_ARCHITECTURES=arm64 \
         -DCMAKE_OSX_SYSROOT=$(xcrun --show-sdk-path)

# Build the dependencies
# This can take 30-60 minutes
make -j$(sysctl -n hw.ncpu)
```

**Note:** If dep_OpenSSL fails with a "Usage" message, ensure `OrcaSlicer/deps/OpenSSL/OpenSSL.cmake` is updated to hardcode `set(_cross_arch "darwin64-arm64-cc")`:

```bash
...
# Replace set(_cross_arch "darwin64-${CMAKE_OSX_ARCHITECTURES}-cc") with
set(_cross_arch "darwin64-arm64-cc")
...
```

#### 3. Generate Xcode Project
Once dependencies are at 100%, navigate back to the root to generate the IDE project.

```bash
cd ../..
mkdir xcode_build && cd xcode_build

# Generate the .xcodeproj file
# We explicitly point to the built deps and the Homebrew xz (LibLZMA)
cmake .. -G Xcode \
    -DCMAKE_PREFIX_PATH="$PWD/../deps/build/OrcaSlicer_dep/usr/local" \
    -DCMAKE_OSX_SYSROOT=$(xcrun --show-sdk-path) \
    -DLIBLZMA_INCLUDE_DIR=$(brew --prefix xz)/include \
    -DLIBLZMA_LIBRARY=$(brew --prefix xz)/lib/liblzma.dylib
```

#### 4. Post-Generation Setup (In Xcode)

In the menu bar:

- **Product > Scheme > OrcaSlicer**
- **Product > Scheme > Edit Scheme...**
   - Under **Run > Info**, set **Build Configuration** to `RelWithDebInfo`
   - Under **Run > Options**, uncheck **Allow debugging when browsing versions**
- **Product > Run**

#### 5. Update `OrcaSlicer/.gitignore`:

```bash
# Add
xcode_build/
deps/usr/
```


---


## Troubleshooting (macOS Apple Silicon)

#### 1. Error: `LibLZMA not found` or `Could NOT find LibLZMA`
**Cause:** macOS includes a version of `liblzma`, but it often lacks the header files or the versioning required by OrcaSlicer's dependencies (like `OpenVDB`). **Solution:** Install `xz` via Homebrew and explicitly point CMake to the Homebrew paths:

```bash
-DLIBLZMA_INCLUDE_DIR=$(brew --prefix xz)/include
-DLIBLZMA_LIBRARY=$(brew --prefix xz)/lib/liblzma.dylib
```

#### 2. Error: OpenSSL fails with `Usage: Configure...`
**Cause:** The OpenSSL configuration script fails to detect the arm64 architecture automatically, resulting in an invalid target string like `darwin64--cc`. **Solution:** Manually hardcode the architecture in `deps/OpenSSL/OpenSSL.cmake`. Change the Apple section to:

```CMake
elseif(APPLE)
    set(_cross_arch "darwin64-arm64-cc")
```

#### 3. Error: `No CMAKE_C_COMPILER could be found` (Xcode Generator)
**Cause:** Your system is likely using the "Command Line Tools" directory, but the Xcode generator (`-G Xcode`) requires the full Xcode application path to find `xcodebuild`. **Solution:** Switch the active developer directory to the full Xcode app:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

#### 4. Error: App crashes on launch or shows missing icons
**Cause:** When running from the Xcode debugger, the "Working Directory" defaults to the build artifacts folder, which doesn't contain the `resources` (images, shaders, textures). **Solution:** In Xcode, go to **Product > Scheme > Edit Scheme > Run > Options**, and set the **Custom Working Directory** to the absolute path of your `/resources` folder.

#### 5. Error: `ld: warning: ignoring duplicate libraries`
**Cause:** This occurs because the OrcaSlicer dependency tree is complex and sometimes links the same static library twice (e.g., `zlib` or `PNG`). **Result:** This is usually harmless. As long as the build reaches 100%, you can ignore these warnings.

