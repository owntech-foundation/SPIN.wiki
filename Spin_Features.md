# Spin features

The SPIN board focuses on delivering a simple and elegant solution for power electronics control specifically or very high-precision measurements and PWM generation in general. This page explains the features of the board, its schematics and pins.

## Board sub-systems

There are two main ways to connect to the SPIN board: Either via USB or via a JTAG. 
The 

```mermaid
graph LR
    A[Computer] --> |Powers or Flashes Code| B(USB)
    subgraph ide1 [Spin]
    B --> C[Protection]    
    C --> |Data| E    
    C --> |+5V| D[LDO]
    D --> |+3.3V| E[Micro-Controller]
    F[JTAG] --> E
    end
    G[STLink] --> F
    H[Computer] --> |Flashes code| G
    subgraph E[Microcontroller]
    I[PWM]
    J[ADC]
    end

```

## Pins and roles

live editor:https://mermaid.live/ doc: https://mermaid-js.github.io/

The SPIN board gives access to all of the pins of its micro-controller, the STM32G474RE.