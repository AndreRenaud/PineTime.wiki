Welcome to the PineTime wiki!

# Useful links
* CPU datasheet: https://infocenter.nordicsemi.com/pdf/nRF52832_PS_v1.1.pdf
* PineTime wiring guide: https://wiki.pine64.org/wiki/PineTime_Devkit_Wiring

# Setting up the tools (Linux & MacOS)
* install openocd
  * Can be found at http://openocd.org
    * Needs to be a new version, try the ones from xpack - https://github.com/xpack-dev-tools/openocd-xpack/releases
 
* install the SDK
  ```sh
  % wget https://www.nordicsemi.com/-/media/Software-and-other-downloads/SDKs/nRF5/Binaries/nRF5SDK1702d674dde.zip
  ```

# Setting up the hardware
* Create a simple OpenOCD config file
  ```sh
  % cat > nrf52.cfg << EOF
  source [find interface/stlink-v2.cfg]
  transport select hla_swd
  source [find target/nrf52.cfg]
  init
  EOF
* Check that OpenOCD can talk to the hardware by dumping the INFO.PART register located at address 0x10000100. It should read back as 0x52832
  ```sh
  % openocd -f nrf52.cfg -c "mdw 0x10000100 ; exit"
  Open On-Chip Debugger 0.10.0
  Licensed under GNU GPL v2
  For bug reports, read
  	http://openocd.org/doc/doxygen/bugs.html
  Info : The selected transport took over low-level target control. The results might differ compared to plain JTAG/SWD
  adapter speed: 10000 kHz
  Info : Unable to match requested speed 10000 kHz, using 4000 kHz
  Info : Unable to match requested speed 10000 kHz, using 4000 kHz
  Info : clock speed 4000 kHz
  Info : STLINK v2 JTAG v17 API v2 SWIM v4 VID 0x0483 PID 0x3748
  Info : using stlink api v2
  Info : Target voltage: 3.193207
  Info : nrf52.cpu: hardware has 6 breakpoints, 4 watchpoints
  0x10000100: 00052832
  ```
* If the hardware is not working properly, the following error will be displayed. Double check the connection set up.
  ```sh
  Error: init mode failed (unable to connect to the target)
  in procedure 'init' called at file "nrf52.cfg", line 4
  in procedure 'ocd_bouncer'
  ```
# Blinky Light Example
* .c,.ld,gcc command line
  ```sh
  % make -C blinky program
  ```