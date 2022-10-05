# Spin features

The SPIN board focuses on delivering a simple and elegant solution for power electronics control specifically or very high-precision measurements and PWM generation in general. This page explains the features of the board, its schematics and pins.

## Board sub-systems

There are 4 main sub systems inside the SPIN board.

- The USB connection and its protection
- The LDO
- The JTAG
- The Microcontroller

The image below illustrates their interconnection.

```mermaid
graph LR
    subgraph ide1 [SPIN]
    B[USB] --> C[Protection]    
    C --> |Data| E    
    C --> |+5V| D[LDO]
    D --> |+3.3V| E[Micro-Controller]
    F[JTAG] --> E
    end
```

### The USB Connection and protection

Using a classic USB-C connector, this part allows the user to connect to the computer to either send data and/or power the SPIN board.

![USB_connector_and_TVS_protection_schematic](uploads/dd825e9a58befe3fa5b80cd2afe6e613/USB_connector_and_TVS_protection_schematic.png "An extract of the SPIN schematic showing the USB connector and its associated TVS protection")

_The schematic of the USB connector and its TVS protection._

 There are three protections in this board. 

1. Electrostatic discharges and Overvoltages protection (TVS) 
2. Computer reverse current/voltage protection (Diode)
3. Computer USB port short circuit (PTC fuse) 

### The LDO

The USB provides the board with +5VDC power. However, the micro-controller requires +3.3V, which is provided via an onboard low dropout (LDO) component. Its schematics are given in the image below. 

![ldo_circuit_schematics](uploads/f3b1cf46cc7e2367497d891e57943d68/ldo_circuit_schematics.png "Details of the schamatics associated with the Low-Dropout feeder embeeded onto the SPIN board")

_The schematics of the LDO implementation used in the SPIN board_

**Important note:** The stability of the LDO requires a dedicated resistor to raise the equivalent series resistance (ESR) of its output capacitor. This is done by resistor R1 in the schematic above. 

For safety reasons, a PTC fuse is connected in the input of the LDO to protect the micro-controller from short-circuits.

### The JTAG

A JTAG allows programming the micro-controller when it does not have a bootloader or using advanced debugging features when necessary. Its schematic is shown in the image below. 

![jtag_spin_schematics](uploads/b0cb23e23098e3fda6072b0f166455c4/jtag_spin_schematics.png "Details of the schematics associated with the JTAG of the SPIN board.")

_Schematics of the JTAG implementation in the SPIN board_

Notice the pull down resistor needed by the STLINKv3 to operate.   

### The micro-controller block

The micro-controller is the brain of the power converter. To drive power electronics, power converters require: 

* A high-resolution PWM peripheral to allow very precise control of the voltage, current or power in the input or output, 
* A PWM peripheral that supports different types of modulation, mainly left-aligned and center aligned
* A very strict timing of the ADC trigger, which provides a very good control of the noise in the measurements used by the control 
* A dedicated floating point unit peripheral for fast calculations needed by complex control loops
* Support for communication peripherals, which provides the power converter with the means of deploying high-level control algorithms

All of these features are present in the micro-controller used in the spin board, the **SMT32G474RE.** 

 

## Pins and roles

live editor:https://mermaid.live/ doc: https://mermaid-js.github.io/

The SPIN board gives access to all of the pins of its micro-controller, the STM32G474RE.