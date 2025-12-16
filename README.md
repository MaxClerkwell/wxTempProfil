# wxTempProfil

A simple temperature profile viewer for visualizing temperature measurements stored in a Redis database.

## Objective

This program connects to a Redis database to retrieve temperature measurements and displays them in a graphical user interface using wxWidgets.

## Requirements

- CMake 3.20
- C++20 compatible compiler

## How to Build

```sh
cmake -B ./build/
cmake --build ./build/
```

## How to Run

```sh
./build/wxTempProfil
```

## License

Licensed under the Apache License, Version 2.0 by Stephan Bökelmann.