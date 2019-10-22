Welcome to the micropython wiki!

Quick ref how to compile:

```
cd ports/stm32
make BOARD=STM32F769DISC USER_C_MODULES=../../../usermods
arm-none-eabi-objcopy -O binary build-STM32F769DISC/firmware.elf upy-f769disco.bin
```