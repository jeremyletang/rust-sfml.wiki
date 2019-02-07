# For GNU Toolchains
* Download the CSFML and SFML zip files from the links at https://github.com/jeremyletang/rust-sfml#prerequisites
* From within the extracted archives:
  * Copy the `*.a` files from `CSFML\lib\gcc` and `SFML\lib` to `C:\Program Files\Rust stable 1.3\bin\rustlib\x86_64-pc-windows-gnu\lib`
* Build your project e.g. using `cargo build --release`
  * Copy the `DLL` files from `CSFML\bin` to `target\release`

# For MSVC Toolchains
* Download the archived precompiled Visual C++ [SFML](https://www.sfml-dev.org/download/sfml/2.5.1/) and [CSFML](https://www.sfml-dev.org/download/csfml/) libraries for SFML.
* From within the extracted archives:
  * Copy the `*.lib` files from `CSFML\lib\msvc` and `SFML\lib` to `C:\Users\[USERNAME]\.rustup\toolchains\[RUST_TOOLCHAIN]\lib\rustlib\[MSVC_TOOLCHAIN]\lib`
  * If you change Rust toolchains, make sure to copy the `*.lib` files to the new toolchain's directory as well.
* Build your project
  * Copy the `*.dll` files from `CSFML\bin` to the working directory of your compiled executable (usually `target\debug` or `target\release`)
  * Note: You only need to copy the `*.dll` files that correspond to the rust-sfml modules you are using. e.g.  copy `csfml-graphics-2.dll` if your code contains `using sfml::graphics`.
