### This Wiki Page is for converting your ST-Link (on your Nucleo-64 dev board) to a SEGGER J-Link, which allows you to better debug RTOS applications.  

#### Some Notes:
- This guide is not done, as I have not been able to program an STM32 with the J-Link using this method. 

#### Step 1: Download Files (for Linux/WSL, download TGZ versions, aside from the reflash utility)
[J-Link Software and Documentation Pack](https://www.segger.com/downloads/jlink#MCU-Link)  
WINDOWS ONLY: [ST-Link Reflash Utility](https://www.segger.com/downloads/jlink#MCU-Link)  
[Ozone - The J-Link Debugger](https://www.segger.com/downloads/jlink#MCU-Link)  
 
#### Step 2: Re-flash ST-Link to J-Link - USE WINDOWS MACHINE ONLY  
Plug in a micro USB cable to CN1 on the Nucleo board and attach it to your
Windows PC.  
Open STLinkReflash_<version>.exe.    
Read through and accept the two license agreements.      
Select the first option: Upgrade to J-Link.    

#### Step 3: Setting up J-Link in WSL/Linux
Assuming that the J-Link software .tgz file was downloaded into the ~/Downloads folder, run the following commands to unpack the J-Link software:  
```
sudo mkdir /opt/SEGGER
sudo mv ~/Downloads/JLink_Linux_V810l_x86_64.tgz /opt/SEGGER
sudo tar xf /opt/SEGGER/JLink_Linux_V810l_x86_64.tgz
sudo chmod a-w /opt/SEGGER/JLink_Linux_V810l_x86_64
```
Copy the udev rules over from the J-Link software folder by running the following commands:
```
sudo cp /opt/SEGGER/JLink_Linux_V810l_x86_64/99-jlink.rules /etc/udev/rules.d/99-jlink.rules
sudo udevadm control --reload-rules
```
Add the J-Link folder to your PATH variable by running the following commands:
```
sudo vim ~/.bashrc
```
At the end of the file, add the following lines: 
```
export PATH="/opt/SEGGER/JLink_Linux_V810l_x86_64/:$PATH"
```
Run the following to reset path var:
```
source ~/.bashrc
```
Verify that PATH has been updated: 
```
echo $PATH
```




