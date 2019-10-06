**MSI-MPSoC ORGANIZATION**

Master Slave Interface (MSI) is a model of communication where one device has unidirectional control over other devices. A master is selected from a group of eligible devices, with the other devices acting in the role of slaves. The ARM Advanced Microcontroller Bus Architecture (AMBA) is an open-standard, on-chip interconnect specification for the connection and management of functional blocks.

**INPUTS/OUTPUTS AMBA3 AHB-Lite**

| Port         |  Size  | Direction | Description                                            |
| -------------| ------ | --------- | ------------------------------------------------------ |
| `HRESETn`    |    1   |   Input   | Asynchronous active low reset                          |
| `HCLK`       |    1   |   Input   | System clock input                                     |
|              |        |           |                                                        |
| `IHSEL`      |    1   |   Output  | Provided for AHB-Lite compatibility – tied high ('1')  |
| `IHADDR`     | `XLEN` |   Output  | Instruction address                                    |
| `IHRDATA`    |   32   |   Input   | Instruction data                                       |
| `IHWRITE`    |    1   |   Output  | Instruction write                                      |
| `IHSIZE`     |    3   |   Output  | Transfer size                                          |
| `IHBURST`    |    3   |   Output  | Transfer burst size                                    |
| `IHPROT`     |    4   |   Output  | Transfer protection level                              |
| `IHTRANS`    |    2   |   Output  | Transfer type                                          |
| `IHMASTLOCK` |    1   |   Output  | Transfer master lock                                   |
| `IHREADY`    |    1   |   Input   | Slave Ready Indicator                                  |
| `IHRESP`     |    1   |   Input   | Instruction Transfer Response                          |
|              |        |           |                                                        |
| `DHSEL`      |    1   |   Output  | Provided for AHB-Lite compatibility – tied high ('1')  |
| `DHADDR`     | `XLEN` |   Output  | Data address                                           |
| `DHRDATA`    | `XLEN` |   Input   | Data read data                                         |
| `DHWDATA`    | `XLEN` |   Output  | Data write data                                        |
| `DHWRITE`    |    1   |   Output  | Data write                                             |
| `DHSIZE`     |    3   |   Output  | Transfer size                                          |
| `DHBURST`    |    3   |   Output  | Transfer burst size                                    |
| `DHPROT`     |    4   |   Output  | Transfer protection level                              |
| `DHTRANS`    |    2   |   Output  | Transfer type                                          |
| `DHMASTLOCK` |    1   |   Output  | Transfer master lock                                   |
| `DHREADY`    |    1   |   Input   | Slave Ready Indicator                                  |
| `DHRESP`     |    1   |   Input   | Data Transfer Response                                 |