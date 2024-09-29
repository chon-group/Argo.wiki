|[Examples](Examples)|[Tools](Tools)|[Wiki](Home)|
|--------------------|----------------------------|------------|

First, you need install the SimulIDE on your computer.
Follow the steps below:

1. Install the [SimulIDE distributed by ChonGroup](https://github.com/chon-group/dpkg-simulide). In a terminal run the commands below:
    ```sh
    echo "deb [trusted=yes] http://packages.chon.group/ chonos main" | sudo tee /etc/apt/sources.list.d/chonos.list
    sudo apt update
    sudo apt install linux-headers-`uname -r` chonos-simulide chonos-serial-port-emulator
    ```
2. After this: (1) execute the SimulIDE; (2) click on _open a circuit_; (3) open the circuit file at _/opt/group.chon/simulide/examples/Chon/Blink_

    ![simulIDE](.imgs/simulIDE.png)

3. Finally: (1) connect the arduino serial port to the [chonos serial port emulator](https://github.com/chon-group/dpkg-virtualport-driver) at _/dev/ttyExogenous0_;  (2) start the simulation.

    ![simulIDE_Starting](.imgs/simulIDE_starting.png)