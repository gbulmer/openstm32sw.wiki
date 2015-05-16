## Build instructions

### Download: 
open cmd and cd to desired download location

`git clone https://github.com/gbulmer/openstm32sw.git`

`cd openstm32sw`
`cd stm32f4`
`cd maple-bootloader`
`make`

if successful, you will find the maple-bootloader/bootloader in build dir  

maple_boot.bin  

maple_boot.elf  


you can use stlink utility to flash the bootloader to your board  

building libmaple for stm32f4;  

assuming you are still in maple-bootloader dir  

`cd ..`
`cd libmaple`
`make library`
  

while building libmaple if you get error; (*funcPtr) defined but not used  

edit  

`libmaple/usb/usb_hardware.c`
and comment line 87; as /*typedef void (*funcPtr)(void);*/  

`make clean`
`make library`