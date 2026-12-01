Snake ai
========

An attempt of a unbeatable snake ai using only simple and fast algorithms.

Instructions:
* Space - Pause/Unpause
* Return - Single step when paused
* (not implemented) Backspace - Undo last step (requires --save-states to be enabled)


Arguments: `--no-gui`, `--show-path`, `--show-search`, `--delay <ms>`,
`--startlen <n>`, `--save-state` (see `--help`).

Building
========

With CMake (the old `Matmakefile` for matmake2 is kept, but CMake is the
documented way). It needs SDL2:

    git submodule update --init
    cmake -S . -B build
    cmake --build build
    ./build/snake-ai

For the web, with Emscripten:

    emcmake cmake -S . -B build-web
    cmake --build build-web

This gives `build-web/snake-ai.html`. Set `-DWEB_SHELL_FILE=<file>` to use
another Emscripten shell page.

Status
======

* Native: builds with current gcc and clang (one missing `<cstddef>`
  include was added) and runs, in a window or with `--no-gui`. In a test
  run without graphics it ate about 670 apples (length 680) in 20
  seconds. The TODO above lists the case the ai does not handle yet.
* Web: the code already had an `emscripten_set_main_loop` path. Not tested
  in a browser yet; the web build has no command line arguments.
