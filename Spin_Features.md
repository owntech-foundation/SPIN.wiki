# Spin features

The SPIN board focuses on delivering a simple and elegant solution for power electronics control specifically or very high-precision measurements and PWM generation in general. This page explains the features of the board, its schematics and pins.

## Sub-systems

There are a total of 

```mermaid
graph TD
        A[Computer] --> B(USB)
        B --> C[Protection]
        C --> D[Micro-Controller]
        D <-- E[JTAG]
        E <-- F[Computer]
```


|  Sub-system Name | Role description |
|-----------------|------------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

## Pins and roles


live editor:https://mermaid.live/ doc: https://mermaid-js.github.io/

The SPIN board gives access to all of the pins of its micro-controller, the STM32G474RE.