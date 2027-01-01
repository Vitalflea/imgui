# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A fork of [ocornut/imgui](https://github.com/ocornut/imgui) (`master` branch, so no docking or multi-viewports) repackaged as a Visual Studio static library.

- The whole upstream tree was moved from the repo root into `imgui/src/`, with the source contents unchanged on `master`. Paths in upstream docs, comments and commits (`imgui.cpp`, `backends/...`, `docs/...`) are relative to `imgui/src/` here.
- The fork's own files are `imgui.slnx`, `imgui/imgui.vcxproj` and its `.filters`. Upstream's `.github/` (CI) was removed.
- Keeping `imgui/src/` close to upstream keeps future merges easy.

## Build

Needs the VS 2026 toolset (`v145`). MSBuild is not on PATH, so locate it first (PowerShell, from the repo root):

```powershell
$msbuild = & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -latest -requires Microsoft.Component.MSBuild -find 'MSBuild\**\Bin\MSBuild.exe' | Select-Object -First 1
& $msbuild imgui.slnx /m /p:Configuration=Debug /p:Platform=x64 /v:minimal
```

- Configurations are `Debug`, `Release` and `Final` (Release without debug info). Platforms are `x64` and `x86`; the solution's `x86` is `Win32` in the vcxproj.
- Output is `bin/imgui/<x64|Win32>/<Configuration>/imgui.lib`.
- The library contains the core, the demo, and only the Win32 and DX11 backends. To ship another backend, add its `.cpp` to `imgui.vcxproj`.
- It links the static CRT (`/MT`, `/MTd`), so consuming projects must match. `src` and `src/backends` are exposed as public include directories.
- Settings are repeated for each of the six configuration/platform pairs in `imgui.vcxproj`; change all of them together.

## Testing

There is no test suite or linter in this repo (upstream's tests live in the separate `imgui_test_engine` repo). The closest thing to a smoke test is `example_null`, which runs the demo window headlessly for 20 frames:

```powershell
$ex = 'example_null'
& $msbuild "imgui\src\examples\$ex\$ex.vcxproj" /p:Configuration=Debug /p:Platform=x64 /p:PlatformToolset=v145 /p:WindowsTargetPlatformVersion=10.0 "/p:OutDir=$PWD\bin\imgui\examples\$ex\" "/p:IntDir=$PWD\bin\imgui\examples\$ex\obj\" /v:minimal
& "bin\imgui\examples\$ex\$ex.exe"
```

Use `$ex = 'example_win32_directx11'` for an interactive check with the backends this fork ships. The examples compile the sources directly rather than linking `imgui.lib`.

The toolset and SDK overrides are needed because the example projects target older ones. The output overrides matter because the `examples/*/...` rules in `.gitignore` are anchored to the root and no longer match `imgui/src/examples/`.

## Architecture

**Layers.** Core (`imgui*.cpp`) has no platform or graphics dependencies. An application pairs it with one Platform backend (input, timing, cursor, windowing, e.g. `imgui_impl_win32`) and one Renderer backend (textures and drawing, e.g. `imgui_impl_dx11`).

**Frame flow.** Backends queue input through `io.AddXXXEvent()`, then `NewFrame()` processes it. Widget calls both handle interaction and append to per-window `ImDrawList`s. `Render()` collects these into `ImDrawData`, which the renderer backend draws. Backends also service texture create/update/destroy requests from `ImDrawData::Textures`, because the font atlas grows dynamically (`ImGuiBackendFlags_RendererHasTextures`, see `docs/BACKENDS.md`).

**State.** Everything lives in `ImGuiContext`, reached through the global `GImGui` (conventionally `ImGuiContext& g = *GImGui;`). Widgets are identified by an `ImGuiID` hashed from their label and the window's ID stack; the application holds no widget objects. A typical widget computes its bounding box, calls `ItemSize()` and `ItemAdd()`, runs `ButtonBehavior()` or similar, then renders.

**Where things are:**
- `imgui.h` is the public API. `imgui_internal.h` holds the context, window and table structures and internal helpers, with no compatibility guarantee.
- `imgui.cpp` covers windows, input, navigation, popups, settings and debug tools. `imgui_widgets.cpp`, `imgui_tables.cpp` (also legacy Columns) and `imgui_draw.cpp` (draw lists, font atlas) cover the rest.
- `imgui_demo.cpp` is the reference for how to use each feature.
- These files are very large. Each starts with an index of `// [SECTION]` markers; grep for those to navigate.
- `imconfig.h` holds compile-time options, all commented out by default. Options that change struct layout must be identical in the library and everything that includes `imgui.h`; alternatively define `IMGUI_USER_CONFIG`.
- `imstb_*.h` are stb libraries with local modifications, so don't replace them with stock versions.

## Windows 98 style (`win98` branch only)

- `#define WIN98` in `imconfig.h` enables it. Commenting it out must leave rendering identical to `master`.
- The implementation, theme and embedded fonts are in `imgui/src/imgui_win98.inl`, which `imgui_draw.cpp` includes, so no project file lists it. Upstream files only contain small `#ifdef WIN98` hooks that call into it. Keep new work in the `.inl` so merges from `master` stay easy.
- After merging upstream, check for new `ImGuiCol_` entries: `StyleWin98()` must set every color, because unset ones are transparent. Also check for new code that draws frames without `RenderFrame()` or `RenderFrameBorder()`, since those provide the sunken bevel.
- `StyleColorsDark()`, `StyleColorsLight()` and `StyleColorsClassic()` all redirect to `StyleWin98()`, which loads the fonts only if the atlas is empty. Applications wanting their own default font must load it first.
- The fonts lack some ASCII characters, so fallbacks are merged into them. They are CC BY-SA 3.0 (`misc/fonts/MS-Sans-Serif-LICENSE.txt`).
- Checkmarks, tabs, slider grabs and dropdown arrows are not Windows 98 styled yet.

## Code style (from upstream's `docs/CONTRIBUTING.md`)

- 4 spaces, `local_variable`, `FunctionName()`, `MemberName`, C-style casts. `// Text comment` has a space; `//CommentedOutCode();` does not.
- Minimal C++11 and no modern C++ idioms, even though `imgui.vcxproj` compiles with `stdcpplatest`.
- Upstream records changes in `docs/CHANGELOG.txt`, breaking ones also under "API BREAKING CHANGES" in `imgui.cpp`, and backend changes in the changelog at the top of each backend file.
