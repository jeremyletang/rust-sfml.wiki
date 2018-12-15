🚧🚧🚧🚧🚧I still need time to finish it (@fabienjuif) 🚧🚧🚧🚧🚧
🚧🚧I want to make a small paragraph about using it into your project, and then standardize how I export env variable 🚧🚧


# Prerequisites
  * **git**: `brew install git`
  * **cmake**: `brew install cmake`

# Running examples
In this page we don't install libraries to the system (we are not calling sudo make install).

## Fetching dependencies
```sh
## create your project name
mkdir my-project
cd my-project

## create a vendors directory containing dependencies
mkdir vendors
cd vendors
## rust-sfml
git clone https://github.com/jeremyletang/rust-sfml.git
## CSFML
git clone https://github.com/SFML/CSFML.git
cd CSFML
### - latest stable release
git checkout $(git describe --tags $(git rev-list --tags --max-count=1))
cd ..
## SFML
git clone https://github.com/SFML/SFML.git
cd SFML
### - latest stable release
git checkout $(git describe --tags $(git rev-list --tags --max-count=1))
cd ..
```

## Building dependencies
```sh
## SFML
cd SFML
cmake .
make all
cd ..

## CSFML
cd CSFML
### - tell CSFML where to find SFML
export SFML_DIR="$(pwd -P)/../SFML"
cmake -DCMAKE_MODULE_PATH="$SFML_DIR/cmake" .
make all
cd ..
```

## Launch pong example
```sh
cd rust-sfml

## telling where to find dependencies libs
export LIBRARY_PATH=$(pwd)/../SFML/lib:$(pwd)/../CSFML/lib
export DYLD_LIBRARY_PATH=$(pwd)/../SFML/lib:$(pwd)/../CSFML/lib

## runing pong example
cd examples
cargo run --example pong
```