# openslinky

**openslinky — Slinky client, but open source.**

- **Reversed from:** `slinky_beta` (`libslinky.dll`, 64-bit Windows PE64 hybrid C++/JNI/JVMTI/OpenGL Minecraft 1.7.10 & 1.8.9 ghost client, `46,087,920` bytes, SHA-256 `cc96a657c49c9aac0da696c3c61cde1b44ec39a0ae08f9a1d2198dc16a13cf81`)
- **Attribution:** **Zero human — 100% reversed, unpacked, devirtualized, deobfuscated, and rewritten from scratch by Gemini 4 Neon (xhigh).**
- **Backup Mirror (DMCA / Takedown Fallback):** [https://deobf.su/yxzero/openslinky](https://deobf.su/yxzero/openslinky)

Every packing layer, VMProtect 3.8 virtual machine, control-flow mutation, obfuscated import thunk, embedded `.class` payload, JNI mapping table, and module was recovered **purely through static analysis and offline symbolic/concrete emulation** without executing `slinky_beta`. All vendor DRM, licensing, HWID fingerprinting, telemetry, and anti-debug logic has been cleanly reconstructed in [`src/vendor/`](src/vendor/) for inspection only and is **completely disconnected** from `libslinky.dll`.


---

## Architecture & Repository Layout

```text
openslinky/
├── CMakeLists.txt          # CMake build: javac -> asset embedding -> libslinky.dll (+ isolated libslinky_vendor.a)
├── cmake/
│   └── embed_assets.py     # Generates embedded_assets.hpp/.cpp from fonts, PNGs, and compiled .class files
├── assets/
│   ├── fonts/              # Inter-Medium.ttf, Inter-Bold.ttf
│   └── images/             # logo.png
├── java/
│   ├── src/                # SlinkyHooks13.java (23 JNI hook trampolines) & SlinkyChannelHandler.java (Netty queue)
│   └── stubs/              # Minimal compile-time io.netty.* stubs for standalone javac --release 8 builds
├── third_party/            # jni, cjson, glad, nanovg, minhook, curl (header + Win32 shim for vendor reference target)
└── src/
    ├── main.cpp            # Clean DllMain & slinky_init entrypoint (zero vendor calls)
    ├── core/               # JVM/JVMTI attach, window hook lifecycle, keybind & command dispatch
    ├── bytecode/           # JVM classfile constant-pool/method rewriter & JVMTI ClassFileLoadHook for 9 MC classes
    ├── hooks/              # 23 JNI hook callbacks, Netty packet bridge, OpenGL 3D/2D passes, custom raycast
    ├── minecraft/          # 419-slot dynamic mappings (1.7.10 & 1.8.9: Vanilla, MCP/Lunar, Forge SRG), JNI wrappers, helpers
    ├── events/             # 27-channel priority-sorted event bus & Module base structure
    ├── config/             # cJSON settings & .slinky/ profile manager
    ├── commands/           # Chat command processor (!f, !gui, !! escape)
    ├── gui/                # OpenGL 3 FBO + NanoVG ClickGUI, widgets, color picker, modals, HUD/notifications
    ├── modules/            # All 67 modules: combat (17), movement (10), visual (15), world (7), utility (18)
    ├── util/               # Math/AABB, xoshiro128+/drift RNG, timers, Win32 WndProc/GLFW input, filesystem
    └── vendor/             # Isolated reference reconstruction of Slinky DRM/auth/HWID/telemetry/anti-debug (unreferenced)
```

---

## Building from Source

### Prerequisites
- **MinGW-w64 GCC** (`gcc` / `g++` with C++20 support)
- **CMake 3.20+** and **Ninja**
- **JDK 9+** (`javac` supporting `--release 8`)
- **Python 3.8+**

### Build Commands
```powershell
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

### Outputs
- `build/libslinky.dll` — Clean, standalone x64 client DLL ready to inject into Minecraft 1.7.10 or 1.8.9 (Vanilla, Forge, OptiFine, or Lunar/MCP). Contains **zero** vendor/auth/telemetry/anti-debug code.
- `build/libslinky_vendor.a` — Standalone static archive built solely to verify that the reconstructed reference code in [`src/vendor/`](src/vendor/) compiles cleanly.
