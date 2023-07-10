## Hasn't this been done before?
Yes. DX7 emulation has been achieved to very good levels of quality by several different closed and open projects and some of those projects have involved running the emulation on the RaspberryPi Pico and other similar MCUs. Most notably the [dexed](https://www.kvraudio.com/product/dexed-by-digital-suburban) project.

## Would you like some help with this project?
Sorry, but no. The most enjoyable part of a project is the research, writing, debugging and optimising the code. However, please feel free to fork the project or take parts of the code and do your own thing* with it.

*MIT license permitting

## Does the project use or depend on code from third party projects?
For the RPi Pico target, no not directly. All source built into the `picoDX7.uf2` image is either in this repo or from the [Platform](https://github.com/AnotherJohnH/Platform) repo. NOTE: The RPi Pico has a small boot ROM which always runs after a reset.

The native test target depends on [SDL2](https://www.libsdl.org).