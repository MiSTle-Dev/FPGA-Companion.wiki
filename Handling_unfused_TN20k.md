## Tang Nano 20k manufacturing versions and implications

onboard BL616 µC usability for enhanced firmware

| TN20k Type   |eFuse|fpga partner firmware |FPGA-Companion firmware|FPGA Flash Programmer|
|--------------|-----|------------          |---------              |--                   |
|TN20k unmarked|No   |No                    |No, [^1]               |Yes, friend_20k      |
|TN20k unmarked|No   |No                    |Yes, [^2] Addr 0x0     |mutual exclusive [^3]|
|TN20k 3921    |No   |No                    |Yes, Addr 0x0          |mutual exclusive [^3]|
|TN20k 3921    |Yes  |Yes, 0x0              |Yes, Addr 0x40000      |Yes, fpga_partner    |

[^1]: external µC required: M0S Dock, PiPico or ESP32  
[^2]: HW modification required to make compatible, Capacitor C51 removal  
[^2]: Restricted to single firmware at a time. ``friend_20k`` for FPGA programming or the ``FPGA-Companion`` for the OSD  

It turned out Sipeed has started to encrypt the firmware (and eFuse) to prevent clones of their boards as you cannot install their firmware on a device without matching encryption keys. This also means that early boards won't be able to use any recent firmware like as they also lack this key.

In order to allow user's to make use of the bl616 µC while maintaining copy protection a new firmware called ``fpga_partner`` (1st stage, addr 0x0) was created that basically starts another firmware (2nd stage) at addr 0x40000 if no PC USB port (FPGA Programmer) detected. 


# Symptoms non matching fw/hw combination


# TN20k 3921 PCBA with eFuse
In ideal world you own a TN20k 3921 PCBA with eFuse. Just use the ``BLFlashCube`` application and program fpga_companion_NANO20K_cfg.ini and thats it.

# TN20k 3921 PCBA NOT eFused
Basically you do both ROM and FPGA bitstream programming with the TN20k factory firmware [friend_20k](https://github.com/harbaum/MiSTeryNano/tree/main/firmware/friend_20k) and then as last step overwrite with ``fpga_companion_NANO20K_unfused_cfg.ini``. You will instantly loose bitstream programming capability but have FPGA-Companion running. If you want to flash a new core then first [friend_20k](https://github.com/harbaum/MiSTeryNano/tree/main/firmware/friend_20k) need to programmed and after that you can start with programming a new core and maybe needed ROM. After that once again overwrite friend_20k with ``fpga_companion_NANO20K_unfused_cfg.ini`` to get fpga-companion again up and running.

# TN20k unmarked PCBA NOT eFused
Old HW suffer a design flaw that had been so far irelevant. An excessive Capacitor ``C51`` [> location](\.assets/rework_c51.png) blocks the SPI HW Interface in between BL616 and FPGA needed for the Companion firmware communication. For the dauntless there is an option to unsolder the C51 capacitor in order to make stoneold TN20k from HW point of view compatible to run the FPGA-Companion. There is a serious risk of damaging the board during rework ! You will need a rework place with magnifying glass / microscope, soldering iron and expericence in SMD rework tasks. 

