# Havoc

Havoc is a personal C++ game engine project for exploring graphics programming and game engine architecture. It uses OpenGL for graphics and a separate application, HavocLand, to exercise the engine.

## Build system

The primary build system is **Premake 5**. The root `premake5.lua` defines a Windows x64 workspace with Debug and Release configurations:

| Project | Type |
| --- | --- |
| Havoc | C++ static library |
| HavocLand | C++ console application and startup project |

The workspace also includes build definitions for fmt, GLFW and GLAD.

## Dependencies

- [GLFW](https://www.glfw.org/) — window and input management
- [GLAD](https://glad.dav1d.de/) — OpenGL function loader
- [GLM](https://github.com/g-truc/glm) — mathematics
- [fmt](https://github.com/fmtlib/fmt) — formatting
- [stb_image](https://github.com/nothings/stb) — image loading
- OpenGL (Windows: `opengl32.lib`)

fmt, GLFW and GLM are Git submodules. The remaining dependency paths are defined in the Premake script.

## Requirements

- Windows x64
- Git
- [Premake 5](https://premake.github.io/download/)
- Visual Studio 2022 with the **Desktop development with C++** workload and Windows SDK

Add the Premake executable to your PATH, or substitute its full path in the commands below.

## Clone

```sh
git clone https://github.com/JoelMTom/Havoc.git
cd Havoc
git submodule update --init --recursive
```

Some submodules use SSH URLs. If you do not have a GitHub SSH key configured, use HTTPS for that operation instead:

```sh
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init --recursive
```

## Generate and build

From the repository root, generate a Visual Studio solution:

```sh
premake5 vs2022
```

Open `Havoc.sln` in Visual Studio, select **Debug | Win64** or **Release | Win64**, and build the solution. Run **HavocLand**, the startup project.

Alternatively, from a Visual Studio Developer Command Prompt:

```bat
msbuild Havoc.sln /m /p:Configuration=Debug /p:Platform=Win64
msbuild Havoc.sln /m /p:Configuration=Release /p:Platform=Win64
```

The configured output directories are:

```text
bin/<configuration>-<system>-<architecture>/<project>/
bin-int/<configuration>-<system>-<architecture>/<project>/
```

For example, the Debug executable is expected at:

```bat
bin\Debug-windows-x86_64\HavocLand\HavocLand.exe
```

Debug builds enable symbols and the debug runtime. Release builds enable optimization and the release runtime.

## Project layout

```text
Havoc/
|-- premake5.lua
|-- CMakeLists.txt
|-- Havoc/
|   |-- src/
|   `-- Dependencies/
`-- HavocLand/
```

## CMake and platform support

A root `CMakeLists.txt` (minimum CMake 3.10) is also present. It defines a standalone executable from `Havoc/Main.cpp`, rather than the static engine library, HavocLand application and dependency targets defined by Premake. That source path could not be confirmed, so CMake is not currently documented as a complete alternative build.

The Premake workspace explicitly targets Windows x64 and links the Windows OpenGL library. Linux support would require changes to the build configuration and platform-specific code.

## Build troubleshooting

- Initialize all Git submodules before running Premake.
- Verify that the checked-out dependencies contain the Premake scripts referenced by the root workspace.
- If library names, include paths or platform settings differ in the checked-out dependency revisions, adjust the build definitions accordingly.
- Use Visual Studio's Clean Solution and Rebuild Solution commands to regenerate build products.

These instructions describe the checked-in build configuration; a clean end-to-end build has not been verified here.
