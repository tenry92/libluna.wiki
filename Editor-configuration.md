In order to get valid autocompletions, there are configurations you should add to your editor's project/workspace file.

The settings assume *libluna* to be in *libs/libluna* and the CMake build to be in *build*. Adjust the values accordingly if you have other locations.

In addition, it assumes */usr/bin/g++* for the compiler. Adjust to your needs.

## Visual Studio Code

In your project's root, create `.vscode/settings.json` (if not already existing) and ensure it has at least the following settings:

```json
{
  "C_Cpp.default.includePath": [
    "${workspaceFolder}/libs/libluna",
    "${workspaceFolder}/build/libs/libluna"
  ],
  "C_Cpp.default.cppStandard": "c++17",
  "C_Cpp.default.compilerPath": "/usr/bin/g++"
}
```

The *compilerPath* is required so the editor can find C++ standard includes such as `<functional>`.

## Zed

The Zed editor uses a clangd language server and looks for a `.clangd` file in the project's root folder. Create this file and add the following YAML content:

```yaml
CompileFlags:
  Add:
    - "-std=c++17"
    - "-I/absolute/path/to/game/libs/libluna"
    - "-I/absolute/path/to/game/build/libs/libluna"
```

It does not appear you can add relative paths here.
