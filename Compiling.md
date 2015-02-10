# Prerequisites

`tensor` requests a C++11 capable compiler. Additional requirements include:

* Boost 1.55
* CMake 3
* Python 2.6+, if compiling the Python interface (we additionally require Boost.Python).

If compiling the distributed backend the following are additional requirements:

* MPI
* [Cyclops](https://github.com/solomonik/ctf)
* [Elemental](https://github.com/elemental/Elemental)

## Boost

To install Boost on Mac using [Homebrew](http://brew.sh) type

    % brew install boost --c++11

Boost.Python is provided by a different Homebrew recipe:

    % brew install boost-python --c++11

## CMake

To install CMake on Mac using [Homebrew](http://brew.sh) type

    % brew install cmake

