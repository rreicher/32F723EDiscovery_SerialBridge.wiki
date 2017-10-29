# Welcome to the 32F723EDiscovery_SerialBridge wiki!

## Hardware needed:
[32F723EDiscovery Board](http://www.st.com/en/evaluation-tools/32f723ediscovery.html) 

## Software:
[SW4STM32 Eclipse IDE](http://www.openstm32.org/HomePage).

## How does it works:
This project perform as serial bridge between two U(S)ART peripherals embedded into STM32F723.
The incoming byte received by one serial uart is transmitted to the other one.

The code use STLinkV2-1 VCP USART6 which use PC6 for TX line and PC7 for RX line. USART6 is configured as first Serial port with following settings 8, N, 1, 115200. 
The second serial peripheral used is UART7 and is available on PMOD connector on the STM32F723 Discovery board.
PF7 is TX line and PF6 is RX line. The settings for UART7 are same than USART6 below.
The project is writen with STM32Cube_FW_F7_V1.8.0 library. All needed files are copy as static library into the project directory.
Both serial communication for USART6 and UART7 use interrupt method for receive incoming byte. When any byte is received, an interrupt handler will handle the ASCII character and store it into a buffer. And transmit it to another U(S)ART.
For transmit, both peripherals use DMA methods one byte at a time.
If no character are received, the STM32F723IE Cortex-M7 is goes into sleep mode and wait.
The system clock use the 25MHz external crystal. And PLL will produce 200MHz for HCLK.

## How to use it:
You need to plug the board to your computer with 
A micro usb cable on STLink2-1 (CN1) 
You should install STLink drivers [here](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html) (depending your operating system), and the board is normally recognized as VCP. 
Then you need a USB to serial adaptater (FTDI like) and connect it to PMOD connector (P2) on pin PMOD#2 pin 2 and PMOD#3 pin 3.
Open your prefered terminal (Putty, Teraterm...) and configure a first session for STLINKV2-1 VCP (8, 1, N, 115200) and do the same for a second session corresponding to your USB to serial adaptater.

Reset the board (black button). Any text wrtitten into first terminal should be transmitted to a second terminal windows.
And vice-versa.








