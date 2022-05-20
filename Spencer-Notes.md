# My movement config
```
    simple_clock_face,
    world_clock_face,
    sunrise_sunset_face,
    thermistor_readout_face,
    probability_face,
    moon_phase_face,
    stopwatch_face,
    voltage_face,
    preferences_face,
    set_time_face,
```

# Commands I run a lot during development
Move to directory where most of the dev happens
`cd projects/Sensor-Watch/movement/make`

Rebuild and launch dev server
`rm -rf build && emmake make && python3 -m http.server --directory build`

Build UF2 file (`watch.uf2` is inside the build folder after this)
`rm -rf build && make`

# Installing supporting software packages
- Install `emmake` with `brew install emscripten`
- How to install ARM GNU Toolchain on Ubuntu: https://lindevs.com/install-gnu-arm-embedded-toolchain-on-ubuntu/
  - This worked on WSL2 on windows. I don't think the `make install` command to upload to the watch worked though, I always had to drag and drop the UF2 which is ok
  - After following the above instructions, had to add `source /etc/profile` to my ~/.zshrc to get the arm commands on my PATH
- I installed `sudo apt install python-is-python3` to make `python` map to Python 3