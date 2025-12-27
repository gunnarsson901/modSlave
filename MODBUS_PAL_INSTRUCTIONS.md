# ModbusPal Simulation Instructions

This project includes a Modbus TCP server simulation using [ModbusPal](https://sourceforge.net/projects/modbuspal/), configured to mimic an Arduino Opta PLC.

## Prerequisites

- **Java Runtime Environment (JRE):** You need Java installed to run the `.jar` file.
  - Install on Ubuntu/WSL: `sudo apt-get install openjdk-17-jre`

## Files

- **`modbuspal.jar`**: The simulator application.
- **`opta.xmpp`**: The project configuration file mapping the Opta's I/O.

## Running the Simulator

1.  **Start the Application:**
    Run the following command in your terminal:
    ```bash
    java -jar modbuspal.jar opta.xmpp
    ```

2.  **Using the GUI:**
    - The ModbusPal window will open with the "Arduino Opta" slave (ID 1) pre-loaded.
    - Click the **"Run"** button to start the TCP server.
    - **Note on Ports:** By default, Modbus uses port `502`. On Linux/WSL, binding to ports below 1024 requires root privileges (`sudo`). If you run without `sudo`, you may need to change the port to `5050` or `5020` in the ModbusPal settings (or via the "Link settings" button).

## Modbus Mapping (Slave ID 1)

This configuration simulates the inputs and outputs of an Arduino Opta.

| Type               | Address (0-based) | Name        | Description           |
| :----------------- | :---------------- | :---------- | :-------------------- |
| **Coils**          | 0                 | Relay 1     | Output Relay 1        |
|                    | 1                 | Relay 2     | Output Relay 2        |
|                    | 2                 | Relay 3     | Output Relay 3        |
|                    | 3                 | Relay 4     | Output Relay 4        |
| **Discrete Inputs**| 0 - 7             | Input 1 - 8 | Digital Inputs        |
| **Holding Registers**| 0               | Analog In 1 | Simulated Analog 1    |
|                    | 1                 | Analog In 2 | Simulated Analog 2    |
|                    | 2                 | Status Code | System Status (Def: 1)|
|                    | 3                 | Heartbeat   | Counter/Alive signal  |

## Modifying Values

- Click on the "eye" icon next to the slave "Arduino Opta" to open its editor.
- You can manually toggle the **Coils** and **Discrete Inputs**.
- You can type new values into the **Holding Registers**.

## Automation

To simulate dynamic values (like a changing analog sensor):
1.  Open the slave editor.
2.  Click the "Automation" tab.
3.  Add a "Linear" or "Random" generator to register `0` or `1` to see values change automatically over time.
