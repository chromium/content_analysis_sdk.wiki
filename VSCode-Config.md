Install the C++ and CMake extensions for VSCode.

To support linting and building from VSCode, enter the
following into `.vscode/settings.json`:

# Linux
```
{
    "cmake.sourceDirectory": "${workspaceFolder}",
    "cmake.buildDirectory": "${workspaceFolder}/build"
}
```

# Windows
```
{
    "cmake.sourceDirectory": "${workspaceFolder}",
    "cmake.buildDirectory": "${workspaceFolder}/build",
    "cmake.generator": "Visual Studio 17 2022"
}
```
For the `cmake.generator` field, pick the [supported cmake generator](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#visual-studio-generators) for the compiler you intend to use.