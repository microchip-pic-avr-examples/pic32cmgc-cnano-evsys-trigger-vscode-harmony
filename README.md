<!-- Please do not change this html logo with link -->
<a target="_blank" href="https://www.microchip.com/" id="top-of-page">
   <picture>
      <source media="(prefers-color-scheme: light)" srcset="images/mchp_logo_light.png" width="350">
      <source media="(prefers-color-scheme: dark)" srcset="images/mchp_logo_dark.png" width="350">
      <img alt="Microchip Technologies Inc." src="https://www.microchip.com/content/experience-fragments/mchp/en_us/site/header/master/_jcr_content/root/responsivegrid/header/logo.coreimg.100.300.png/1605828081463/microchip.png">
   </picture>
</a>

# Using the Event System (EVSYS) Peripheral to Trigger Events in PIC32CM GC Devices

This example project uses the PIC32CM GC00 Curiosity Nano + Touch Board to demonstrate how to generate and trigger events using EVSYS channels. In this example, the External Interrupt Controller (EIC) generates an event when the SW0 pin is pressed, and the PORT event input toggles the output pin connected to LED0.

## Related Documentation

- [PIC32CM Product Page](https://www.microchip.com/en-us/products/microcontrollers/32-bit-mcus/pic32-sam/pic32cm-gc?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-GC00&utm_content=pic32cmgc-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08)

## Software Used

- [Visual Studio Code® (VS Code®) v1.142](https://code.visualstudio.com/Download) or newer
- [MPLAB® Tools for VS Code® Extension Pack v1.2.8](https://www.microchip.com/en-us/tools-resources/develop/mplab-tools-vs-code?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-GC00&utm_content=pic32cmgc-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08) or newer
- [MPLAB® XC32 v6.00](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers/xc32?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-GC00&utm_content=pic32cmgc-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08) or newer
- [Microchip PIC32CM-GC00 Series Device Support v1.0.27](https://packs.download.microchip.com/#collapse-Microchip-PIC32CM-GC00-DFP-pdsc) or newer

## Hardware Used

- [PIC32CM GC00 Curiosity Nano + Touch Evaluation Kit](https://www.microchip.com/en-us/development-tool/ev23z30a?utm_source=GitHub&utm_medium=TextLink&utm_campaign=MCU8_PIC32CM-GC00&utm_content=pic32cmgc-cnano-evsys-trigger-vscode-harmony-github&utm_bu=MCU08)

   <img src="images/EV23Z30A.png" alt="Curiosity Nano Development Board" width="400">

- USB Type-C® cable

## Operation

### EVSYS Operation

The EVSYS allows autonomous, low-latency, and configurable communication between peripherals. Several peripherals can be configured as event generators, whose actions can trigger other peripherals (event users) to perform certain operations. The EVSYS consists of several channels that route the events from event generators to users. Each event generator can be selected as a source for multiple channels, but a channel cannot be set to use multiple event generators at the same time.

In this example, the event generator is the EIC connected to SW0 of the board. The EIC is configured to generate an event when a falling edge is detected on the pin. The event user is the PORT event input connected to LED0 of the board. It toggles the output of the LED0 pin each time it gets an event. An EVSYS channel connects the two: the channel takes its event from the EIC, and the PORT user listens to that channel. When SW0 is pressed, the event goes through the channel and LED0 toggles, with no CPU code involved. 

## Running the Example Project

1. Connect the USB Type-C Debugger Connector of the PIC32CM GC00 Curiosity Nano board to a PC using a USB Type-C cable.
2. If it is not already installed on the system, download and install the latest version of VS Code and the MPLAB Tools for VS Code extension.
3. If it is not already installed on the system, download and install the MPLAB XC32 C compiler v6.00 or newer.
4. Clone or download this project from GitHub to the local machine.
5. If downloaded as a `.zip` file, extract the files to a location as close as possible to the root directory (e.g., C:/) before moving to the next step.
6. In VS Code, go to _File>Open Folder_. Navigate to the location where the project was extracted and select the `pic32cmgc-cnano-evsys-trigger-vscode-harmony` folder. Click the **Select folder** button to open the project. The MPLAB extension will automatically detect it as an MPLAB project.

    **Figure 1.** Opening the VS Code® Project

    ![Open Project Window](images/OpenProject.png)

7. Press CTRL+Shift+P to open the command palette. Type `MPLAB CMake: Clean and build` and select it. Choose the default configuration for building the project.

   **Figure 2.** Clean and Build Command

   ![Clean and Build](images/CleanAndBuild.png)

   Wait for the build to finish. Verify that the terminal displays the message `CMake Build successful. (exit code 0)`.

   **Figure 3.** Build Successful

   ![Build Successful](images/BuildSuccessful.png)

8. Press CTRL+Shift+P again. Type `MPLAB: Program device` and select it.

   **Figure 4.** Program Device Command

   ![Program Device](images/ProgramDevice.png)

9. Verify that the program is running (see Figure 5). LED0 will toggle when SW0 is pressed.

    **Figure 5.** Program Complete

    ![Program Complete](images/ProgrammingComplete.png)

10. <a id="mplab-kit-information"></a>*(Optional)* To look up the details behind the settings used in this example, such as pin assignments and peripheral signal routing, open the **MPLAB: Kit Information** tab by selecting the PIC32CM GC00 Curiosity Nano + Touch kit in the MPLAB view of the VS Code sidebar.

    **Figure 6.** MPLAB® Tools

    ![MPLAB Tools](images/KitViewer.png)

    **Figure 7.** MPLAB® Kit Information

    <img src="images/KitViewerTab.png" alt="Kit Information" width="600">

## MPLAB® Code Configurator (MCC) Project Configuration

This example project is preconfigured to work out of the box. To view or verify the configuration of the individual components of the application, the example project can be opened by launching MCC and opening its configuration.

**Figure 8.** Project Components

![Project graph](images/ProjectGraph.png)

### EIC Configuration

In the **Project Graph** tab, click the EIC block to open the EIC Configuration window and verify that the EIC is configured as an event generator as follows. 

**Figure 9.** EIC Configuration

![EIC Configuration](images/EICConfig.png)

### Port Configuration

In the **Project Graph** tab, click the System block to open the System Configuration window and verify that Port A is configured as an event user as follows. 

**Figure 10.** Port Configuration

![PORT Configuration](images/PORTConfig.png)

### EVSYS Configuration

Open the Event Configurator tool from the Plugins section in the **Project Graph** tab to verify that the EVSYS Channel 0 is configured as follows.

**Figure 11.** EVSYS Configuration

![EVSYS Configuration](images/EVSYSConfig.png)

### Pin Configuration

Open the Pin Configurator tool from the Plugins section in the **Project Graph** tab to verify that the following pins are configured as expected in the Pin Settings table.

**Table 1.** PIC32CM GC00 Curiosity Nano Board Pin Configuration

| Pin Number | Pin ID | Custom Name | Function         | Direction | Latch |
| ---------- | ------ | ----------- | ---------------- | --------- | ----- |
| 28         | PC03   | SW0         | EIC_EXTINT3      | N/A       | N/A   |
| 44         | PD07   | LED0        | GPIO             | Out       | Low   |

For the pin allocations of the board, refer to the Kit Pinout Viewer or the [Kit User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/DEV/ProductDocuments/UserGuides/PIC32CM-GC00-Curiosity-Nano-Touch-DS50004123.pdf), both of which can be opened from the **MPLAB: Kit Information** tab (see [Step 10](#mplab-kit-information)).

## Application Source Code

**Note:** The main application code is intentionally left empty. The EIC, EVSYS channel, and PORT event input carry out the entire operation in hardware. No CPU code is needed.

### Include Headers

```c
#include <stddef.h>                     // Defines NULL
#include <stdbool.h>                    // Defines true
#include <stdlib.h>                     // Defines EXIT_FAILURE
#include "definitions.h"                // SYS function prototypes
```

### `Main()` Application Code

```c
int main ( void )
{
    /* Initialize all modules */
    SYS_Initialize ( NULL );

    while ( true )
    {
        /* Maintain state machines of all polled MPLAB Harmony modules. */
        SYS_Tasks ( );
    }

    /* Execution should not come here during normal operation */

    return ( EXIT_FAILURE );
}
```

## Conclusion

The EVSYS peripheral allows autonomous, low-latency, and configurable communication between peripherals. Its channels facilitate connections between the peripherals that generate events, called event generators, and the peripherals that respond to these events, called event users. This peripheral improves system efficiency by directly connecting peripherals to each other and reducing the effort to manage states and events. Using MCC Harmony further simplifies the setup and configuration of the EVSYS and other peripherals, making it easier to connect them in software.