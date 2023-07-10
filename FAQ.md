## Hasn't this already been done?
Yes. DX7 emulation has been achieved to very good levels of quality by several different projects and some of those projects have even involved running the emulation on the RaspberryPi Pico and other similar MCUs. Most notably the dexed project.

## Would you like some help with this project?
Sorry, but no. The most enjoyable part of a project is the research and then writing and debugging the code. However, please feel free to fork the project or take parts of the code and do your own thing* with it. Unlikely to be interested in taking any updates back.

*MIT license permitting

## Does the project use or depend on code from third party projects?
For the RPi Pico target, no not directly. All source built into the picoDX7.uf2 image is either in this repo or from the [Platform](https://github.com/AnotherJohnH/Platform) repo. NOTE: The RPi Pico has a small boot ROM which always runs after a reset.

The native test target depends on [SDL2](https://www.libsdl.org).