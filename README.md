# FreeRTOS Parking System

**Live interactive demo:** [link2004tw.github.io/projects/freertos-parking-system/](https://link2004tw.github.io/projects/freertos-parking-system/) — browser simulation of the documented gate logic (no board needed).

A compact embedded parking-management system for the **Tiva C Series LaunchPad**
(TM4C123GH6PM), built on **FreeRTOS**. It models a single-barrier parking garage:
entry control, a shared spot count, a gate state machine, and obstacle safety —
all coordinated between concurrent tasks through FreeRTOS primitives instead of
superloops and flags.

## Features

- **Spot accounting** with a counting semaphore — 5 spots, entry denied when full
- **Gate state machine**: `IDLE_CLOSED → OPENING → IDLE_OPEN → CLOSING → IDLE_CLOSED`,
  with a `STOPPED_OBSTACLE` safety state
- **Obstacle detection**: a gate that is closing stops when the obstacle sensor fires
- **Button-driven simulation** of car arrival (SW2) and obstacle presence (SW1)
- **LED indicators**: green = gate open / exited, red = closing / full, blink patterns
  for denial and obstacle events
- **Live spot count** streamed to the debug console (ITM) every 2 seconds
- **Fail-fast startup**: halts with a diagnostic if any kernel object or task
  cannot be created

## Architecture

| Task | Priority | Stack | Responsibility |
|---|---|---|---|
| `vSafetyTask` | 4 | 256 words | Stops the gate on obstacle while closing |
| `vEntryTask` | 2 | 256 words | Handles arrival: takes a spot, runs the gate cycle |
| `vExitTask` | 2 | 256 words | Simulates a parked car (10 s stay), then frees the spot |
| `vDisplayTask` | 1 | 256 words | Prints available spots every 2 s |

Synchronization design:

| Primitive | Type | Purpose |
|---|---|---|
| `xParkingSpotsSemaphore` | Counting (5) | The number of free spots; entry consumes, exit releases |
| `xEntrySemaphore` | Binary | SW2 ISR → entry task |
| `xObstacleSemaphore` | Binary | SW1 ISR → safety task |
| `xExitSemaphore` | Binary | Entry task → exit task ("a car just entered") |
| `xGateStateMutex` | Mutex | Guards `gateState` (helpers: set / get / compare-and-set) |

The state variable is only ever touched through the mutex-guarded helpers
(`GateState_Set`, `GateState_Get`, `GateState_CompareAndSet`), so the safety
task can atomically test-and-stop the gate while the entry task is mid-cycle.

## Hardware

Target: TI Tiva C LaunchPad, TM4C123GH6PM (all I/O on GPIO port F).

| Signal | Pin | Direction | Notes |
|---|---|---|---|
| Red LED | PF1 | out | Gate closing / parking full |
| Blue LED | PF2 | out | reserved |
| Green LED | PF3 | out | Gate open / car exited |
| SW1 (obstacle) | PF4 | in, pull-up | Falling-edge interrupt |
| SW2 (car arrives) | PF0 | in, pull-up | Falling-edge interrupt; PF0 requires unlock |

SW1/SW2 interrupts are configured falling-edge; both are serviced in a single
`GPIOF_Handler` that clears the pending flag, then gives the matching semaphore
from ISR context (`portYIELD_FROM_ISR` requested when a higher-priority task
was woken). IRQ priority (5) is chosen to be at or below
`configMAX_SYSCALL_INTERRUPT_PRIORITY`, as FreeRTOS requires for `*FromISR` calls.

## Console output

`printf` output is retargeted to the **ITM/SWO** channel (`retarget.c`), so the
log stream is visible in the µVision debugger's *ITM Viewer* or any SWO-capable
probe console while the board runs.

## Build and run

1. Install **Keil µVision 5** with the *TM4C123 Series* device pack (and the
   FreeRTOS component via the pack installer / RTE).
2. Open `main.uvprojx`.
3. Build (F7) and flash to the board.
4. Start a debug session and open the ITM Viewer to see the system log.
5. Interact: press **SW2** for a car arriving, **SW1** for an obstacle at the gate.

### What you should see

```
=== Parking System Initialized ===
Max parking spots: 5
Creating tasks...
Starting scheduler...
Entry Task Started
...
Car entering. Spots left: 4
Gate closing...
Car exited. Spots available: 5
```

## Project structure

```
main.c                  Application: tasks, gate state machine, ISRs
main.uvprojx            Keil µVision project
tm4c123gh6pm.h          Tiva C register definitions
Required_Files/         Course I/O helpers (vPrintString, console, retarget)
RTE/                    Run-Time Environment config (FreeRTOS 10.7, startup)
```

## Demo

Demo GIF and hardware photos — coming soon.

## Author

**Fady Joseph Sidhom** — Computer Engineering student, Ain Shams University.
[GitHub](https://github.com/Link2004tw) · [LinkedIn](https://www.linkedin.com/in/fady-joseph-6613b7216/)
