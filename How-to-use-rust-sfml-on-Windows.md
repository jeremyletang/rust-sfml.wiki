# For GNU Toolchains
* Download the CSFML and SFML zip files from the links at https://github.com/jeremyletang/rust-sfml#prerequisites
* From within the extracted archives:
  * Copy the `*.a` files from `CSFML\lib\gcc` and `SFML\lib` to `C:\Program Files\Rust stable 1.3\bin\rustlib\x86_64-pc-windows-gnu\lib`
* Build your project e.g. using `cargo build --release`
  * Copy the `DLL` files from `CSFML\bin` to `target\release`

# For MSVC Toolchains
* Download the archived precompiled Visual C++ [SFML](https://www.sfml-dev.org/download/sfml/2.4.0/) and [CSFML](https://www.sfml-dev.org/download/csfml/) libraries for SFML 2.4.0.
* From within the extracted archives:
  * Copy the `*.a` files from `CSFML\lib\msvc` and `SFML-2.4.0\lib` to `C:\Users\USERNAME\.multirust\toolchains\RUST_TOOLCHAIN\lib\rustlib\MSVC_TOOLCHAIN\lib\`
  * If you change Rust toolchains, you must copy the `*.a` files to the new toolchain's directory as well.
* Build your project
  * Copy the `DLL` files from `CSFML\bin` to the same directory as your compiled executable. (usually `target\debug` or `target\release`)
  * Note: You only need to copy the `DLL` files that correspond to the rust-sfml modules you are using. e.g.  copy `csfml-graphics-2.dll` if your code contains `using sfml::graphics`.
