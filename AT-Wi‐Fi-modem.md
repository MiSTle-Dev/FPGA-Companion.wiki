The FPGA Companion will often run on an MCU with Wi-Fi capabilities. Since release 1.3 the FPGA Companion supports this feature and implements a simple command line interface which tries to resemble the AT command interface of old modems. This is then exposed to a core via the SPI interface, which in turn allows a core to access the AT Wi-Fi modem.

[Video: Going online as if it's 1990](https://www.youtube.com/shorts/LzfyftSwXaw)

# Supported cores

Currently, the [MiSTeryNano](https://github.com/MiSTle-Dev/misterynano), [C64Nano](https://github.com/vossstef/tang_nano_20k_c64), the [NanoApple2](https://github.com/vossstef/NanoApple2) and the [NanoMac](https://github.com/MiSTle-Dev/NanoMac) support the AT Wi-Fi modem by mapping it to a serial (rs232) interface of the retro machine. That way software that was commonly used for this kind of telephone dial-up-connectivity back in den days can now be used with these FPGA cores to dial into BBS's and alike via TCP/Wi-Fi today.

# AT Command Set

* `athelp`: display a help page. May be more up-to-date than this Wiki page
* `atscan`: scan for Wi-Fi networks
* `atssid <ssid>,<passphrase>`: connect to Wi-Fi network
* `atd <server>:<port>`: connect to <server> via TCP <port>
* `ato`: re-enter online mode
* `ath`: hang-up / disconnect from server
* `atpetscii`: PETSCII input
* `atascii`: ASCII input
* `<1sec>+++<1sec>`: escape to offline mode

'atscan` will scan for Wi-Fi networks in the vicinity and will list them with their SSIDs and some additional information. The output of this command may vary slightly between the different MCUs and may look like this:

```
atscan
Scanning...
SSID HomeWiFi, RSSI -72, CH 8, ENTERPRISE
SSID lab, RSSI -51, CH4, WPA2 WPA3 PSK
```

You may then connect to one of these using the `atssid` command with its SSID and the Wi-Fi-key:

```
atssid lab,MySecretKey
Connecting...
Connected
```

You are now connected to the Wi-Fi. The next step is to connect to a TCP based service. You can find several Bulletin-Board-Systems (BBS) as used back in the home computer area, which can today be reached via internet instead of telephone dial-up using the `atd` command. You can find these services e.g. by searching for the name of your favorite retro computer together with the phrase `BBS`. If you e.g. want to dial into [darkforce-bbs](https://www.darkforce.org/) use the `atd` command like this:

```
atd darkforce-bbs-dyndns.org:1040
Using address 50.25.240.165
Connected
```

You are now connected to the BBS and all further data you type will sent out to the BBS and anything the BBS sends back will be sent back to the core.

If you want to communicate with the modem, again, to e.g. hang-up from your side, then after a second of not sending anything send the plus signs `+++` followed by another pause of at least one second. You'll then be back to the AT modem command interface. Any data received from the other side will still be forwarded to you, and you'll continue to see the output from the BBS. But anything you type will not be sent out but instead interpreted as AT commands, again.

To go back online, just enter the `ato` command. To hang up the connection type `ath`:

```
ath
OK

NO CARRIER
```

You are now disconnected.

## PETSCII support

In order to e.g. currently connect to your Wi-Fi, the SSID and the key need to be sent from the retro machine to the MCUs Wi-Fi modem. This requires both sides to use the same character encoding. This is e.g. automatically true for the Atari ST which uses the same ASCII encoding which the AT Wi-Fi modem also uses by default. 

However, the Commodore C64 has its own character encoding named PETSCII and data received from the C64 needs to be interpreted differently by the AT Wi-Fi modem. Thus, the command `atpetscii` allows making the AT Wi-Fi modem correctly convert PETSCII commands sent by the C64 into the encoding the Wi-Fi modem understands and which allow SSIDs, keys and server names to be parsed correctly.

The command `atascii` will return to ACSII mode.