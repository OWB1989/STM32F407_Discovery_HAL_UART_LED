# STM32F407 Discovery – HAL UART and LED Test

Basic test project for the **STM32F407 Discovery** board using the STM32 **HAL**
library. It tests UART communication and controls the on-board LED(s).
Created with **STM32CubeIDE** / **STM32CubeMX**.

## Hardware

- Board: STM32F407G-DISC1 (MCU: STM32F407VGT6)
- USB cable (ST-LINK) for programming and debugging
- UART connection [Logic Analyser, pins PA2,GND and 115200 baud rate]



The full configuration is in `UART_DISC_HAL.ioc` and can be opened with
STM32CubeMX or the CubeIDE configurator.

## Project Structure

```
.
├── Core/                Application code (main.c, interrupts, HAL MSP)
├── Drivers/             STM32F4xx HAL driver and CMSIS (generated)
├── Middlewares/         USB Host library (generated)
├── USB_HOST/            USB Host configuration (generated)
├── UART_DISC_HAL.ioc    CubeMX configuration
└── STM32F407VGTX_*.ld   Linker scripts
```

## Build and Flash

1. Clone the repository:
   ```bash
   git clone https://github.com/OWB1989/STM32F407_Discovery_HAL_UART_LED.git
   ```
2. In STM32CubeIDE: **File → Import → General → Existing Projects into Workspace**,
   and select the cloned folder.
3. **Build** the project (hammer icon).
4. Connect the board and press **Run** or **Debug** to flash it.

The `Debug/` folder is not in the repository. It is generated when you build.


