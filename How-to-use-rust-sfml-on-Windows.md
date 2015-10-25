* Download the CSFML and SFML zip files from the links at https://github.com/jeremyletang/rust-sfml#prerequisites
* From within the extracted archives:
  * Copy the `*.a` files from `CSFML\lib\gcc` and `SFML\lib` to `C:\Program Files\Rust stable 1.3\bin\rustlib\x86_64-pc-windows-gnu\lib`
* Build your project e.g. using `cargo build --release`
  * Copy the `DLL` files from `CSFML\bin` to `target\release`
