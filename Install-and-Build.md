## Installation

### Cloning the Repository

The repository uses git submodules to manage dependencies. To ensure all submodules are cloned properly, add the `--recurse-submodules` argument when doing git clone:

```bash
git clone https://github.com/lasp/cielim.git --recurse-submodules
```

### Dependencies

To build this project, install **Unreal Engine 5.6**. Additionally, the following tools need to be installed and added to your PATH environment variable:

#### Linux
- Automake
- Autoconf
- Libtool
- Make
- CMake (3.0 or higher)
- Python (3.0 or higher)

#### Mac
- Automake: `brew install automake`
- Autoconf: `brew install autoconf`
- Libtool: `brew install libtool`
- Make: `brew install make`
- CMake (3.0 or higher): `brew install cmake`
- Python (3.0 or higher)

#### Windows
- Visual Studio Community 2022 and MSVC Build Tools
- CMake (3.0 or higher)
- Python (3.0 or higher)

These tools are necessary to build Cielim and the third-party libraries it uses. These third-party libraries will be built automatically when building Cielim, but can also be built on their own using the `.sh` build scripts located in the respective folders in `Source/ThirdParty`.

**Windows Additional Step:** Copy and paste the `.dll` files corresponding to the linked `.lib` files for the dynamically linked libraries in your `cielim\Binaries\Win64` directory. These include:
- `libzmq-(version).dll`

---

## Building Cielim

Building, cooking, and packaging Cielim can all be done using the `build.py` script. It accepts the following command line arguments:

- `-b` or `--build` - Build Cielim
- `-c` or `--cook` - Cook the content for Cielim
- `-p` or `--package` - Package the Cielim executable
- `-r` or `--run` - Run Cielim in the editor when other tasks have finished
- `-d` or `--debug` - Specify debug mode: `DebugGame`, `Development`, or `Shipping` (default: `Development`)
- `-x` or `--clean` - Clean temporary build files

Alternatively, you can run `build.py` with no arguments to build, cook, and package Cielim sequentially.

You can also cook and package Cielim from the Unreal Editor for more control over the process.

### Running in Unreal Editor

To run Cielim in the Unreal Editor:
- Double-click on the `cielim.uproject` file to open the editor
- Run Cielim from `build.py` with arguments
- Launch the Unreal Editor from your IDE directly

To generate project files for your IDE, either double-click the `.uproject` file and select "Generate ... project files" or open the `.uproject` with your IDE.

---

## Packaging as Standalone Build

Follow the Unreal Documentation guide for [Releasing Your Project](https://docs.unrealengine.com/5.2/en-US/preparing-unreal-engine-projects-for-release/):

**Settings:**
- Set build configuration to `Development` instead of `Shipping`
- In **Build** → **Advanced Settings**, make sure `Build UAT` is unchecked
- Under **Cooked Platforms**, check `Mac`
- Under **Cooked Cultures**, check `En`
- Under **Cooked Maps**, check only `Lvl_Visualization`
  - **Optional:** If you'd like to build with the Main Menu UI, check `Lvl_MainMenu` as well

Once Project Launcher has completed, locate the application in `/Binaries` and launch from there.

### Using Command Line Arguments (Mac)

Locate the application in `/Binaries` in a terminal and run:

```bash
open cielim.app --args -myflag
```

---

## Support Data

In order to run scenarios of real missions (around Vesta, Bennu, Deimos, or Saturn), download the [support data](https://drive.google.com/drive/folders/1kdPGaJohV3WsWQdnVhGW1yMT7m-Im1FF?usp=sharing) and place it in the `cielim-python` directory.

---