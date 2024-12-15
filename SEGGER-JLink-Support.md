### This Wiki Page is for converting your ST-Link (on your Nucleo-64 dev board) to a SEGGER J-Link, which allows you to better debug RTOS applications.  

#### Step 1: Download Files (for Linux/WSL, download TGZ versions, aside from the reflash utility)
[J-Link Software and Documentation Pack](https://www.segger.com/downloads/jlink#MCU-Link)  
WINDOWS ONLY: [ST-Link Reflash Utility](https://www.segger.com/downloads/jlink#MCU-Link)  
[Ozone - The J-Link Debugger](https://www.segger.com/downloads/jlink#MCU-Link)  
 
#### Step 2: Re-flash ST-Link to J-Link - USE WINDOWS MACHINE ONLY
1. Plug in a micro USB cable to CN1 on the Nucleo board and attach it to your
Windows PC.
2. Open STLinkReflash_<version>.exe.
3. Read through and accept the two license agreements.
4. Select the first option: Upgrade to J-Link.

#### Step 3: 