# Industrial Shields Raspberry Pi PLC Getting Started

The following tutorial is based on the getting started guide [here](https://www.industrialshields.com/slides/slide/getting-started-access-network-wi-fi-os-image-and-ups-395?fullscreen=1)

1. For linux machines go to Network -> Wired -> Network Options (gear icon) -> IPv4
    ```
    IPv4 Method: Manual
    Addresses:
        Address: 10.10.10.23 # if using ethernet 1 use 10.10.11.23
        Netmask: 255.255.255.0
        Gateway: 10.10.10.1 # if using ethernet 1 use 10.10.11.1
    ```

2. Now that have connect your LAN cable to your Linux laptop you can ssh into the controller with the following default credentials (if you are connected to ethernet 0). When asked for password enter 'raspberry'.
    ```
    ssh pi@10.10.10.20
    ```
## Make sure you still have internet on your linux laptop while connected to your controller
1. Show the connection table of your system with the following command. The ethernet connection will be higher on the table.
    ```
    nmcli connection show
    ```

2. Give your wifi connection a lower metric so it will move up the table. The wifi connection needs to be above the ethernet connection.
    ```
    sudo nmcli connection modify "YourWiFiName" ipv4.route-metric 50
    ```

3. Give your ethernet a higher metric and move it down the table, it needs to be below the wifi connection.
    ```
    sudo nmcli connection modify "Wired connection 1" ipv4.route-metric 100
    ```

4. Restart both connection for the modification to take effect.
    ```
    sudo nmcli connection up "YourWiFiName"
    sudo nmcli connection up "Wired connection 1"
    ```