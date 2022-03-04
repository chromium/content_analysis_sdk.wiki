Install the C++ and CMake extensions for VSCode.

To support linting and building from VSCode, enter the
following into `.vscode/settings.json`:

```
{
    "cmake.sourceDirectory": "${workspaceFolder}/demo",
    "cmake.buildDirectory": "${workspaceFolder}/demo/build"
}
```