# AudioDev

An audio player on the STM32F429 with a user interface built on LVGL.

## Features

- **MCU:** STM32F429ZI, STM32CubeIDE project
- **RTOS:** FreeRTOS, with tasks that drive the LVGL timer and tick
- **Storage:** USB host (mass storage class) with FatFs to read files from a USB drive
- **Controls:** two rotary encoders, for selection and volume, plus next, previous and back buttons

## Layout

| Folder | Contents |
|---|---|
| `Core` | Application, FreeRTOS setup and input handling |
| `Drivers` | STM32 HAL and CMSIS |
| `FATFS`, `USB_HOST` | File system and USB host glue |
| `Middlewares` | ST USB host library, FatFs and FreeRTOS |
