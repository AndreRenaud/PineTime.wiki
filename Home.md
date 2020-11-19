Welcome to the PineTime wiki!

# Setting up the tools (Linux & MacOS)
* install nrfjprog
  * Can be found at https://www.nordicsemi.com/Software-and-Tools/Development-Tools/nRF-Command-Line-Tools/Download
  * MacOS
    ```sh
    % brew cask install homebrew/cask-drivers/nordic-nrf-command-line-tools
    ```
  * Linux
    ```sh
    % https://www.nordicsemi.com/-/media/Software-and-other-downloads/Desktop-software/nRF-command-line-tools/sw/Versions-10-x-x/10-11-1/nRFCommandLineTools10111Linuxamd64tar.gz
    $ mkdir nrf
    $ tar -C nrf -x -f nRFCommandLineTools10111Linuxamd64tar.gz
    $ tar -C nrf -x -f nrf/nRF-Command-Line-Tools_10_11_1.tar
    % export PATH=`pwd`/nrf/nrfjprog:$PATH
    ```
* install the SDK
  ```sh
  % wget https://www.nordicsemi.com/-/media/Software-and-other-downloads/SDKs/nRF5/Binaries/nRF5SDK1702d674dde.zip
  ```

# Setting up the hardware
* check module is visible to the tools

# Blinky Light Example
* .c,.ld,gcc command line
* nrfjprog
*