# unclear

unclear is a native desktop application for adding motion blur to videos
through frame blending, with frame interpolation (SVP / RIFE) and GPU
acceleration.

> **unclear is a fork of [blur](https://github.com/f0e/blur) by f0e.**
> All credit for the engine, algorithms and original application belongs to
> f0e. This fork only changes branding (name, icon, window title, installer)
> and is published under the same **GPL-3.0** license — see
> [THIRD-PARTY-NOTICE.md](THIRD-PARTY-NOTICE.md) and [LICENSE](LICENSE).
> Use [blur](https://github.com/f0e/blur) upstream for the original, with the
> author's documentation, Discord community and official releases.

## Windows build (from source)

```
cmake --preset win-release
cmake --build . --preset win-release
```

Requires Visual Studio 2022 Build Tools (C++ workload), CMake ≥ 3.20,
`VCPKG_ROOT` set, and `git submodule update --init --recursive`.

Runtime dependencies (VapourSynth, FFmpeg, plugins, RIFE models) are
collected into `lib/` next to the executables by
`ci/build-dependencies-windows.ps1` (requires 7-Zip on PATH).

An installer can be built with Inno Setup:

```
iscc installer/setup.iss
```

For full usage and configuration documentation, see the
[upstream blur README](https://github.com/f0e/blur#readme) — unclear behaves
identically.

> **⚠️ อย่าใช้ปุ่ม update ในแอป** — โค้ด update-check ยังชี้ไป release ของ
> [blur ต้นฉบับ](https://github.com/f0e/blur) (จำกัด scope การ rebrand ไว้) —
> กดแล้วมันจะติดตั้ง blur ของ f0e มาทับแยกอีกตัว ไม่ใช่อัปเดต unclear
