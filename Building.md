This page will show you how to build OpenSpades

#Notes
 * If you wish just to download the latest dev snapshot, you can go to the [[Snapshots]] page
 * Compiling OpenSpades can take quite some time depending on you computer settings
   * You computer may be slowed down during the build procces
   * It is recommended to spare 30 minutes and leave the computer alone in case its too demanding of your computer
# Windows (7, 8, 8.1, 10)
## Visual Studio 2013
## Visual Studio 2015
 * If you haven't already, install [CMake for Windows](https://cmake.org/download/)
 * Download the [latest source code](https://github.com/yvt/openspades/archive/master.zip)
 * Add external sources and dependencies to OpenSpades
   * Navigate to `Sources/Externals/`
   * Download [the external source code](https://www.dropbox.com/s/pfvk8tns1qgkxpr/OpenSpades-Externals-Windows-VS2015.rar?dl=1)
   * Extract it inside `Sources/Externals`, merging the `lib` and `include` folders
 * Run CMake
   * Open CMake GUI
   * Set the source directory as your root of the source code (e.g `E:\openspades`)
   * Set the build directory as Root/openspades.msvc (eg. `E:\openspades\openspades.msvc`).
   * Press `configure` button
     * If it asks to create the openspades.msvc folder, confirm
     * Set the compiler as Visual Studio 14 (2015) 
     * Make sure its not the 64bit one
   * Press `generate` button
 * Open `openspades\openspades.msvc\OpenSpades.sln` in Visual Studio 2015
 * Build the solution
 * Copy all `.dll files` `from Source/Externals/lib` to the build output directory.
 * Download [Windows release of OpenSpades](https://github.com/yvt/openspades/releases), extract it, and copy `openal32.dll` and `YSRSpades.dll` to the build output directory.

**Note:** If you messed up the CMake process, open again the CMake gui, go to `File` and select `Delete cache`.

**Note 2:** Having trouble? Watch [this video](#)

# Macintosh
# GNU/Linux
## Ubuntu
## (generic)

(stub)
TODO: Raspberry