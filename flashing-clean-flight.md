For flashing cleanflight in stm32f3 discovery, the board should be in dfu mode

https://www.youtube.com/watch?v=Kx7yWVi8kbU

Short `VDD` and `BOOT0` and connect to `USB USER` port to enable **stm32f3** built in usb bootloader

Now flash the firmware and remove the short between `VDD` and `BOOT0`. Reset and you should be able to `connect` (Connection still on `USB USER`)