# Empty-Game

A clean, empty [MonoGame](https://monogame.net/) project for all supported desktop, mobile and web platforms, using the new MonoGame Content Builder.

It contains no game code beyond a minimal `Game1` class and no content - a blank canvas for building any game.

## Solution layout

| Folder | Purpose |
| --- | --- |
| `Source/` | Shared game code, compiled into every platform project. Start in `Game1.cs`. |
| `Resources/` | Your game's identity, icons and platform art, referenced by every platform. One copy of each asset, no duplicates per platform. |
| `Content/` | The Content Builder project. Put your raw assets under `Content/Assets/` and register them in `Content/Builder/Builder.cs`. Content is built automatically as part of each platform build. |
| `Platforms/DesktopGL/` | Cross-platform OpenGL desktop (Windows, Linux, macOS). |
| `Platforms/DesktopGL4/` | Cross-platform OpenGL 4 desktop (Windows, Linux, macOS). |
| `Platforms/DesktopVK/` | Cross-platform Vulkan desktop (Windows, Linux, macOS). |
| `Platforms/WindowsDX/` | Windows DirectX 11 desktop. |
| `Platforms/WindowsDX12/` | Windows DirectX 12 desktop. |
| `Platforms/Android/` | Android mobile (`net10.0-android`). |
| `Platforms/iOS/` | iOS mobile (`net10.0-ios`, requires a Mac to build/deploy). |
| `Platforms/WebGL2/` | WebGL2 browser (`browser-wasm`, requires the `wasm-tools` workload). |

Each folder under `Platforms/` contains only its entry point and platform-specific configuration; all game logic lives once in `Source/`.

## Naming your game

Everything that identifies your game lives in one file, [`Resources/Identity.props`](Resources/Identity.props). Every platform project imports it, so a value set there applies everywhere and no platform project file needs editing.

> [!TIP]
> You can override any of these by editing the `csproj`, manifest or `Info.plist` directly, if you prefer.

| Property | What it sets |
| --- | --- |
| `AssemblyName`, `AssemblyTitle` | The name of the built executable. |
| `ApplicationTitle` | The display name players see on the iOS home screen. |
| `ApplicationId` | Your unique app identity. Becomes the Android package name and the iOS bundle identifier. Change this before publishing to any store. |
| `ApplicationVersion` | Build number, incremented every store submission. Android `versionCode`, iOS `CFBundleVersion`. |
| `ApplicationDisplayVersion` | Public version string. Android `versionName`, iOS `CFBundleShortVersionString`. |

> [!NOTE]
> The Android name shown under the launcher icon is the one exception: it comes from `Resources/Android/Values/strings.xml`, because Android reads it from a string resource so it can be localised.

## Getting started

Creating your project from the command line/terminal is as simple as:

> [!TIP]
> Alternatively, you can use Visual Studio, VS Code or Rider with the .NET templates installed.
> See the [2D beginner tutorial](https://docs.monogame.net/articles/tutorials/building_2d_games/02_getting_started/index.html) for more information on getting your machine set up.

```sh
dotnet new monogame -n MyAwesomeGame --Platforms gl vk dx dx12
cd MyAwesomeGame
dotnet build
dotnet run --project Platforms/DesktopGL
```

> [!IMPORTANT]
> Build the solution once first. The Content Builder is a separate project that the platforms invoke rather than reference, so it needs one solution-wide restore before a single project will build on its own. The root folder holds only the solution, so a bare `dotnet build` builds every project. `dotnet run` still needs `--project` to choose a platform.

Or open the solution in Visual Studio, VS Code or Rider and pick a platform launch profile. The `.vscode` folder holds one build task and one launch profile per selected platform.

> [!TIP]
> The list of platforms supported by the template are as follows:
>
> - gl    - OpenGL Desktop
> - gl4   - OpenGL 4 Desktop
> - vk    - Vulkan Desktop
> - dx    - Windows Desktop DirectX
> - dx12  - Windows Desktop DirectX12
> - android - Android mobile
> - ios - iOS mobile
> - web - WebGL2 browser
>
> run `dotnet new monogame --help` for more details on the parameters for the template.

## Running in the browser

The `web` platform builds your game to WebAssembly and draws with WebGL2. It needs the .NET WebAssembly build tools, installed once per machine:

```sh
dotnet workload install wasm-tools
```

Then run the project. It starts a local web server and prints the address to open:

```sh
dotnet run --project Platforms/WebGL2
```

`Platforms/WebGL2/wwwroot/index.html` is the page that hosts the game. Edit it to change the loading screen, the page title or the favicon. Built content is written to `Platforms/WebGL2/wwwroot/Content/`, so keep that folder out of source control.

To put the game online, publish it and upload the `wwwroot` folder from the publish output to any static web host:

```sh
dotnet publish Platforms/WebGL2 -c Release
```

## Adding content

1. Drop asset files into `Content/Assets/`.
2. Register them in `Content/Builder/Builder.cs` (see the commented examples in `Builder.GetContentCollection()`).
3. Build - the Content Builder runs automatically before compilation and the built content is bundled per platform.
4. Load assets in code with `Content.Load<T>("assetName")`.

## Replacing the placeholder art

All project artwork is located under `Resources/`, linked into the projects that need them. Replace the files in place and keep the names, and every platform that uses one picks up the change.

| Path | Used by |
| --- | --- |
| `Icon.png` | The 1024px master, also linked in as the iOS marketing icon. |
| `Icon.ico`, `Icon.bmp` | All four desktop platforms. |
| `Android/drawable-*/icon.png` | The Android launcher icon, one per screen density. |
| `Android/drawable-*/splash.png` | The Android splash screen. |
| `Android/Values/` | The resource entries that reference the Android art, plus the app name. |
| `iOS/AppIcon.xcassets/` | The remaining iOS app icon sizes. |
| `macOS/Icon.icns` | A macOS `.app` bundle, if you package one by hand. |

Each platform subfolder also holds that platform's manifest, where it has one:

- `iOS/Info.plist` sets supported orientations, status bar and device family for mobile devices.
- `macOS/Info.plist` describes a macOS `.app` bundle, for the DesktopGL, DesktopGL4 and DesktopVK platforms only. It is a template: `macOS/MacBundle.targets` fills in the `$(...)` tokens from `Identity.props` and writes the result next to the binaries. Edit this file, not the generated copy.

## Notes

The MonoGame version is managed centrally in `Directory.Packages.props`, to make it easier to update the entire project at once. You can still override it per project if you need to.

<!--#if (false) -->
## Using this template locally

This section is for working on the template itself and is removed from generated projects.

### Installing

`dotnet new` only creates from templates it has indexed. To index this folder into a throwaway hive to leave the machine's template list untouched:

```sh
dotnet new install . --debug:custom-hive ../mg-hive
dotnet new monogame -n MyGame --Platforms gl -o ../MyGame --debug:custom-hive ../mg-hive
```

Or install normally, so the short name works without the extra flag:

```sh
dotnet new install .
dotnet new monogame -n MyGame --Platforms gl -o ../MyGame
dotnet new uninstall .
```

Either way the install is a live link to this folder: edits here are picked up by the next `dotnet new` without reinstalling, except changes to `template.json`, which need `dotnet new install` again (add `--force` if it reports the template is already installed). Always pass `-o` so the output does not land inside this folder, because anything generated here would be swept into the next project you create.

The template has two short names, `monogame` and `mg-emptygame`, and either works in every command here. An older third-party template on nuget.org also uses `monogame`, so `mg-emptygame` stays unambiguous if both are installed.

### Options

Separate `--Platforms` values with spaces, not commas. The choices are `gl`, `gl4`, `vk`, `dx`, `dx12`, `android`, `ios` and `web`, and the default is `gl4`. Add `--GameTitle "My Game"` to give the game a display name different from the project name. `dotnet new monogame --help` lists everything.

```sh
dotnet new monogame -n MyGame --Platforms gl vk dx dx12 -o ../MyGame
```

### Project names

The name passed with `-n` becomes the namespace, the project file names and the assembly name, so the template reduces it to a valid C# identifier that cannot collide with the template's own types. Spaces, hyphens, dots and other punctuation become underscores, a leading digit gains one in front, and a C# keyword, `Game1` or `Program` gains one at the end. So `-n "My Game"` produces `My_Game.DesktopGL.csproj` and `namespace My_Game`, and `-n class` produces `class_`. The display name players see is kept as typed, in `Resources/Identity.props`, and XML-escaped where it lands in XML, so a game called `Rock & Roll` still produces a valid `Identity.props`. `ApplicationId` is derived separately, from letters and digits only and in lower case, and gains an `app` prefix if the result starts with a digit or is a Java reserved word, so `My Game` gives `com.companyname.mygame`, `3D Game` gives `com.companyname.app3dgame` and `class` gives `com.companyname.appclass`. Every project GUID is regenerated per project.

### Building what you generated

```sh
cd MyGame
dotnet build MyGame.sln
dotnet run --project Platforms/DesktopGL
```

Check Visual Studio as well as `dotnet build`. Visual Studio's MSBuild runs on .NET Framework, so a property function that exists only in .NET Core builds on the command line and fails in the IDE.

### Trying a change

Delete the previous output folder and generate again, or add `--force` to overwrite in place.

### Seeing the template options

The template describes its own options. Ask it rather than reading `template.json`:

```sh
dotnet new monogame --help
```

If you installed into a throwaway hive, add `--debug:custom-hive ../mg-hive` to that command too.

```text
MonoGame Empty Game (C#)
Author: MonoGame Foundation
Description: A clean, empty MonoGame solution for all supported desktop, mobile and web platforms, using the new Content Builder. A single shared Game1 class, an empty content project and one project per platform - a blank canvas for any game.

Usage:
  dotnet new monogame [options] [template options]
  dotnet new mg-emptygame [options] [template options]

Options:
  -n, --name <name>       The name for the output being created. If no name is specified, the name of the output directory is used.
  -o, --output <output>   Location to place the generated output.
  --dry-run               Displays a summary of what would happen if the given command line were run if it would result in a template creation. [default: False]
  --force                 Forces content to be generated even if it would change existing files. [default: False]
  --no-update-check       Disables checking for the template package updates when instantiating a template. [default: False]
  --project <project>     The project that should be used for context evaluation.
  -lang, --language <C#>  Specifies the template language to instantiate.
  --type <project>        Specifies the template type to instantiate.

Template options:
  -G, --GameTitle <GameTitle>                          The display name for your game that players will see. This is also used as the assembly name. Defaults to the project name.
                                                       Type: text
  -P, --Platforms <android|dx|dx12|gl|gl4|ios|vk|web>  Target platforms.
                                                       Type: choice
                                                         gl       Cross-platform OpenGL desktop
                                                         gl4      Cross-platform OpenGL 4 desktop
                                                         vk       Cross-platform Vulkan desktop
                                                         dx       Windows DirectX 11 desktop
                                                         dx12     Windows DirectX 12 desktop
                                                         android  Android mobile
                                                         ios      iOS mobile
                                                         web      WebGL2 browser
                                                       Multiple values are allowed: True
                                                       Default: gl4
```

`Template options` at the bottom is the part specific to this template. Everything above it is standard `dotnet new`. Both template options have short aliases, so `-P gl vk` works as well as `--Platforms gl vk`.

<!--#endif -->
