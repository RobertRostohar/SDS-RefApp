# SDS-RefApp

SDS Reference Application preconfigured for various targets.

## Target: STM32N6570-DK

### Prerequisites

- Required ST tools
    - [STM32CubeProgrammer 2.21.0](https://www.st.com/en/development-tools/stm32cubeprog.html)
        - STM32_SigningTool_CLI: Verify the environment variable `STM32_PRG_PATH` points to the folder that contains `STM32_SigningTool_CLI.exe`

### Initial Setup

Initially the flash algorithm for the STM32N6570-DK board needs to be built. Then the FSBL (First Stage Boot Loader) needs to be built and loaded to the board. This is required only for the first time.

- Open the `STM32N6570-DK/FSBL_LRUN/CubeMX` solution in VS Code.
- Open `CMSIS - Manage Solution Settings` and select the `ExtMemLoader` target set and save the settings.
- Click `Build Solution` to generate the flash algorithm.
- Open `CMSIS - Manage Solution Settings` and select the `FSBL_Appli` target set and save the settings.
- Click `Build Solution` to generate the FSBL binary.
- Set the boot mode configuration in **development mode** (BOOT1 switch position to 1-3) and reset board (required after each power on cycle).
- Click `CMSIS - Views and More Actions` and click `Load application to target`.
- Set the boot mode configuration in **flash mode** (BOOT1 switch position to 1-2) and reset board.
- Green LED should blink.
- Copy the generated flash algorithm `ExtMemLoader.axf` from `STM32N6570-DK/FSBL_LRUN` folder to `STM32N6570-DK/SDS` folder.

### Build and Run/Debug the application

- Make sure that the flash algorithm `ExtMemLoader.axf` is present in `STM32N6570-DK/SDS` folder and the FSBL was built and flashed to the board as described in `Initial Setup` section.
- Open the `STM32N6570-DK/SDS/SDS` solution in VS Code.

#### Build the application

- Click `Build Solution` to generate the application binary.

#### Load application to target

- Set the boot mode configuration in **development mode** (BOOT1 switch position to 1-3) and reset board (only required after each power on cycle).
- Click `CMSIS - Views and More Actions` and click `Load application to target`.
- Set the boot mode configuration in **flash mode** (BOOT1 switch position to 1-2) and reset board.
- Red LED should blink.

#### Debug the application

- **FLASH MODE**
    - Set the boot mode configuration in **flash mode** (BOOT1 switch position to 1-2) and reset board
    - Open `.vscode\launch.json` file and modify configuration named "STLink@pyOCD (launch)" under **initCommands** and **customResetCommands**:
        - Modify the command from **tbreak main** to **thbreak main**
    - Click **Load & Debug application** button and now program should wait in main function to start debug
    - With Continue (F5) button, application should run in flash mode
