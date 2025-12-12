# Cielim Wiki

An open-source, fast, photorealistic camera emulator for space applications. Cielim is developed by the [[Laboratory for Atmospheric and Space Physics](https://lasp.colorado.edu/)](https://lasp.colorado.edu/) (University of Colorado Boulder) for research in astrodynamics and spacecraft mission development and analysis.

## Introduction

Cielim is a camera emulation tool which models both the space environment and cameras in order to generate photometrically calibrated images.

### Name

Cielim is a combination of the word "Ciel" meaning sky in French, and "im" which stands for image.

---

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

Follow the Unreal Documentation guide for [[Releasing Your Project](https://docs.unrealengine.com/5.2/en-US/preparing-unreal-engine-projects-for-release/)](https://docs.unrealengine.com/5.2/en-US/preparing-unreal-engine-projects-for-release/):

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

In order to run scenarios of real missions (around Vesta, Bennu, Deimos, or Saturn), download the [[support data](https://drive.google.com/drive/folders/1kdPGaJohV3WsWQdnVhGW1yMT7m-Im1FF?usp=sharing)](https://drive.google.com/drive/folders/1kdPGaJohV3WsWQdnVhGW1yMT7m-Im1FF?usp=sharing) and place it in the `cielim-python` directory.

---

## Pre-commit

Pre-commit is a tool used to automate code formatting for easy reading, allowing reviewers to focus on architecture rather than simple nitpicks.

### Installing pre-commit

Verify pre-commit is installed:
```bash
$ pre-commit --version
pre-commit 3.6.2
```

If using python virtual environments, activate your environment to use pre-commit.

Then run `pre-commit install` to set up the git hook scripts (must be run inside the repo):
```bash
$ pre-commit install
pre-commit installed at .git/hooks/pre-commit
```

Now `pre-commit` will run automatically whenever you run `git commit`.

When `pre-commit` edits your files, you'll need to add those changes to your commit and commit again.

### Manually Running pre-commit

To manually run pre-commit on specific files:
```bash
$ pre-commit run --files <file>
```

Note: Run this command inside the directory containing the file.

### Formatting Exceptions

To exclude a section of Python code from formatting, wrap it with `# fmt: off` and `# fmt: on`:

```python
# fmt: off
custom_formatting = [
    0, 1, 2,
    3, 4, 5,
    6, 7, 8
]
# fmt: on
```

---

## Troubleshooting

### Common Build Errors

**"Expecting to find a type to be declared in a module rules named 'cielim'"**
- This error indicates an issue in your `Target.cs` or `Build.cs` files. Review and resolve any errors in these files.

**Missing third-party include files**
- One or more third-party libraries haven't been built. Verify all dependencies are installed. Try deleting the `Intermediate` folder in `/cielim` and reopening the `Build.cs` files.

**"Third party library directories could not be found"**
- Git submodules weren't pulled when cloning. Pull the git submodules or manually clone their repositories into their respective folders under the `ThirdParty` folder.

**Errors linking to `UnrealEditor-DetailCustomizations.dylib` or `UnrealEditor-UMGEditor.dylib`**
- This can occur after a UE5 update. Go to Epic Games and "Verify" your current engine version. Launch the editor from Epic Games (by clicking launch on the engine version) to ensure it links all libraries properly.

---

## FAQ

### Mac Build Error: "Platform Mac is not a valid platform to build"

If you encounter the error `"Platform Mac is not a valid platform to build. Check that the SDK is installed properly and that you have the necessary platform support files (DataDrivenPlatformInfo.ini, SDK.json, etc)"`, follow these steps:

1. **Open Xcode and update it** to the latest version

2. **Add Metal options in Xcode settings:**
   - Open Xcode preferences/settings
   - Enable Metal-related development options

3. **Run the first launch command:**
   ```bash
   xcodebuild -runFirstLaunch
   ```

4. **Update the Mac SDK configuration:**
   - Navigate to `Engine/Config/Mac/Mac_SDK.json` (or similar path in your Unreal Engine installation)
   - Change the `MaxVersion` field to a higher number (e.g., `30` or higher)
   
   Example:
   ```json
   {
     "MaxVersion": "30"
   }
   ```

5. **Retry building Cielim**

This issue typically occurs when your macOS version is newer than what Unreal Engine expects by default. Updating the `MaxVersion` tells Unreal Engine to accept your newer macOS SDK.