# KeyFlux RGB bring-up (WSL2)

Temporary hardware test for KeyFlux_Arrow + KeyFlux_Num. Uses existing PB6 inverted LED6028 driver; first 15 pixels and next 17 pixels display opposite green/blue colors, swapping every two seconds. Both colors use value 24/255. Remaining pixels are sent zero. No I2C transactions, USB HID initialization, UART initialization or settings flash writes. The old keyboard firmware is retained but incompatible with the new MCP23017 wiring.

## Build on WSL Ubuntu

```sh
sudo apt update
sudo apt install -y gcc-arm-none-eabi libnewlib-arm-none-eabi cmake ninja-build openocd
cmake -S . -B build/keyflux-rgb -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/gcc-arm-none-eabi.cmake -DCMAKE_BUILD_TYPE=Release -DKEYFLUX_RGB_ONLY=ON
cmake --build build/keyflux-rgb --parallel
arm-none-eabi-size build/keyflux-rgb/f1board.elf
arm-none-eabi-objcopy -O binary build/keyflux-rgb/f1board.elf build/keyflux-rgb/f1board.bin
```

## Flash through CMSIS-DAP

Attach the actual CMSIS-DAP debugger to WSL using usbipd-win (if not already attached), then check `lsusb`. Connect SWD to the keyboard application MCU U25, not debugger MCU U4. Check target power and common ground.

```sh
sudo openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f1x.cfg -c "adapter speed 1000" -c "program {build/keyflux-rgb/f1board.elf} verify reset exit"
```

Use Release for the existing cycle-counted RGB output. Actual compilation and electrical operation require verification on the target. Do not flash the old keyboard firmware onto the new MCP23017 boards.
