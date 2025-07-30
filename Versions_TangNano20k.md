## Tang Nano 20k manufacturing versions and implications

onboard BL616 µC usability for enhanced firmware

| TN20k Type   |fused|fpga partner firmware |FPGA-Companion firmware|FPGA Flash Programmer|
|--------------|-----|------------          |---------              |--                   |
|TN20k unmarked|No   |No                    |No, [^1]               |Yes, friend_20k      |
|TN20k unmarked|No   |No                    |Yes, [^2], Addr 0x0     |mutual exclusive [^3]|
|TN20k 3921    |No   |No                    |Yes, Addr 0x0          |mutual exclusive [^3]|
|TN20k 3921    |Yes  |Yes, Addr 0x0         |Yes, Addr 0x40000      |Yes, fpga_partner    |

[^1]: external µC required: M0S Dock, PiPico or ESP32  
[^2]: HW modification required to make compatible, Capacitor removal  
[^3]: Restricted to single firmware at a time. ``friend_20k`` for FPGA programming or alternatively ``FPGA-Companion`` for the OSD  

It turned out Sipeed has started to encrypt the firmware (OTP fused) to prevent clones of their boards as you cannot install their firmware on a device without matching encryption keys. This also means that early boards won't be able to use any recent firmware like as they also lack this key.

In order to allow user's to make use of the bl616 µC while maintaining copy protection a new firmware called ``fpga_partner`` (1st stage, addr 0x0) was created that basically starts another firmware (2nd stage) at addr 0x40000 if no PC USB port (FPGA Programmer) detected. 

**Programmer Toolset**  
[BouffaloLabFlashCube Version 1.1 for ***_cfg.ini**](\.assets/bouffalo_flash_cube-1.1.zip)  
[BouffaloLabDevCube Version 1.9 for single ***.bin**](https://dev.bouffalolab.com/media/upload/download/BouffaloLabDevCube-v1.9.0.zip)  

# Problem Description
It is so far impossible to figure out if you have a **fused** 3921 assembly that is compatibe with ``fpga_partner`` or an **unfused** one.  
The only way is to try it out by programming the ``fpga_companion_NANO20K_cfg.ini`` and handle according to the sympthoms you will face.

# Symptoms improper fw/hw combination
In case the firmware signature does not match with the one from that bl616 accepts you will continue to see the device as ``USB Serial Device (COMxyz)`` (Linux ``Bouffalo CDC DEMO``) mode after a power cycle. Not even the ``UPDATE`` button have to be pressed and bl616 stays as long in that state till a proper matching firmware is loaded + power cycled.  
In case you see a new ``USB Serial Port (COMxyz)`` (Linux ``FTDI USB Serial Device``) everything is fine and you are lucky owner of a fused PCBA.  

In a nutshell all possible combinations:
|programmed firmware|power cycle|bl616 in Device Manager|TN20k type|unbrick remedy|
|--------------|-----|------------|-|-|
|``fpga_companion_NANO20K_cfg.ini``|>|``USB Serial Device (COMxyz)``|unfused|friend_20k_cfg.ini|
|``fpga_companion_NANO20K_cfg.ini``|>|``USB Serial Port (COMxyz)``|**fused**|not neededed|
|``friend_20k_cfg.ini``|>|``USB Serial Device (COMxyz)``|**fused**|fpga_companion_NANO20K_cfg.ini|
|``friend_20k_cfg.ini``|>|``USB Serial Port (COMxyz)``|unfused|not needed|
|``fpga_companion_NANO20K_unfused_cfg.ini``|>|no new serial device/port|unfused|not needed|
|``fpga_companion_NANO20K_unfused_cfg.ini``|>|``USB Serial Device (COMxyz)``|**fused**|fpga_companion_NANO20K_cfg.ini|

# TN20k 3921 PCBA fused

<img width="590" height="241" alt="tn20k3921" src="https://github.com/user-attachments/assets/0264fbc9-35ab-4c79-8eca-5248f7856646" />

In ideal world you own a newer TN20k 3921 PCBA that is fused. Just use the ``BouffaloLabFlashCube`` application and program ``fpga_companion_NANO20K_cfg.ini`` and that's it.  
A user reported that ``bl616_fpga_partner_20kNano.bin`` had to be programmed at Addr 0x0 using Bouffalo**LabDevCube** once. After that all subsequent updates of ``fpga_companion_NANO20K_cfg.ini`` using ``BouffaloLabFlashCube`` had been sucessful.

# TN20k 3921 PCBA NOT fused
Basically you do both ROM and FPGA bitstream programming with the TN20k factory firmware [friend_20k_cfg.ini](https://github.com/harbaum/MiSTeryNano/tree/main/firmware/friend_20k) and then as last step overwrite with ``fpga_companion_NANO20K_unfused_cfg.ini``. You will instantly loose bitstream programming capability but have FPGA-Companion running. If you want to flash a new core then first [friend_20k_cfg.ini](https://github.com/harbaum/MiSTeryNano/tree/main/firmware/friend_20k) need to programmed and after that you can start with programming a new core and maybe needed ROM using Gowin/ openFPGAloader. After that once again overwrite friend_20k with ``fpga_companion_NANO20K_unfused_cfg.ini`` to get FPGA-Companion again up and running.

# TN20k unmarked PCBA NOT fused
Old HW suffer a design flaw that had been so far irelevant. An excessive Capacitor ``C51`` [> location](\.assets/rework_c51.png) blocks the SPI HW Interface in between BL616 and FPGA needed for the Companion firmware communication. For the dauntless there is an option to unsolder the C51 capacitor in order to make stoneold TN20k from HW point of view compatible to run the FPGA-Companion. There is a serious risk of damaging the board during rework ! You will need a rework place with magnifying glass / microscope, soldering iron and expericence in SMD rework tasks.
