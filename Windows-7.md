# Windows 7
The Windows archive on the [releases](https://github.com/mhonert/chess/releases/latest) page comes bundled with the **WAVM** WebAssembly runtime.
It provides the best performance, but unfortunately does not support Windows 7.

To run the engine in Windows 7 you can use an alternative WebAssembly runtime called **Wasmer**:
- [Download](https://github.com/wasmerio/wasmer/releases) and install the **Wasmer** runtime
- Download the standalone ```engine.wasm``` file
- Configure your UCI client (e.g. Arena) to run the engine with **Wasmer**
  - ```C:\Program Files (x86)\Wasmer\bin\wasmer.exe run --backend llvm C:\Engines\Wasabi\engine.wasm```
  - the paths (```C:\...```) might need to be adapted, depending upon where you installed Wasmer and saved the engine.wasm file

Please note that **Wasmer** is currently around 30% slower than **WAVM**, which means that the Chess engine will lose some ELO points.