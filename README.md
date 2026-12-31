# ASL

ASL is the standard library for [Arctyx](https://github.com/Karutoh/Arctyx). It builds as a static `.arclib` and as a shared library for x64 and AArch64 on Linux, Windows, and macOS. Each form has a debug build and a release build.

The library currently provides `Str`, `Vector`, and `Console`. `BaseFile` and `File_Windows` are present as stubs.

## Requirements

- [ArctyxTools](https://github.com/Karutoh/Arctyx) from a local build or an [Arctyx release](https://github.com/Karutoh/Arctyx/releases)

## Releases

[GitHub Releases](https://github.com/Karutoh/ASL/releases) contain prebuilt packages:

- `asl-linux-x64.tar.gz`
- `asl-linux-aarch64.tar.gz`
- `asl-windows-x64.zip`
- `asl-macos-arm64.tar.gz`
- `asl-macos-x64.tar.gz`

Each archive includes `LICENSE` and two directories, `debug` and `release`. Both directories contain `ASL.arclib` and the shared library for that platform: `ASL.so` on Linux, `ASL.dll` on Windows, and `ASL.dylib` on macOS.

A tag named `v*`, `alpha-v*`, or `beta-v*` publishes the packages. Pushes and pull requests to `main` build and test the same packages. Each CI job downloads the latest matching archive from the [Arctyx releases](https://github.com/Karutoh/Arctyx/releases), builds the four ASL libraries, links `tests/smoke.actx` against each one, and compares the printed lines with `tests/smoke.txt`.

## Build

From the repository root, with `ArctyxTools` on `PATH`:

```bash
ArctyxTools --release --library --arch x64 --target linux -o ASL.arclib ASL.arctyx
ArctyxTools --release --shared --arch x64 --target linux -o ASL.so ASL.arctyx
ArctyxTools --debug --library --arch x64 --target linux -o ASL.arclib ASL.arctyx
ArctyxTools --debug --shared --arch x64 --target linux -o ASL.so ASL.arctyx
```

Other shared-library targets use `-o ASL.dll` on Windows and `-o ASL.dylib` on macOS, with the matching `--arch` and `--target`. The static library is always `ASL.arclib`.

`ASL.arctyx` sets `entry=Main.actx`, `output=ASL`, `arch=x64`, `target=linux`, `mode=release`, and `kind=shared`. Command-line flags override the matching project values. If `--heap` is omitted, the compiler loads the heap unit from the folder that contains `ArctyxTools`.

## Usage

Link a static or shared library when compiling a program. ArctyxTools adds `.so`, `.dll`, or `.dylib` when a project file names a shared library without its extension. A static library keeps `.arclib`.

```bash
ArctyxTools --release --arch x64 --target linux -o smoke ASL.arclib tests/smoke.actx
ArctyxTools --release --arch x64 --target linux -o smoke ASL.so tests/smoke.actx
```

An Arctyx Studio project names the shared library the same way:

```text
library=../ASL/ASL
```

Include the source units when the program compiles ASL itself:

```text
#Include "Str.actx"
#Include "Vector.actx"
#Include "Console.actx"
```

`Str_8` is `Str<Char_8>`. `Console::Write` and `Console::WriteLn` write UTF-8 text and return the byte count. `Console::Read` fills a `Str_8` from standard input.

## License

ASL is licensed under the Apache License 2.0. See `LICENSE`.
