# stm32-freertos-uart-dma-telemetry
FreeRTOS firmware on STM32F207 measuring DMA vs. polling UART CPU load — 99.8% CPU reduction (28%→0.04%) verified on real hardware, with a 500µs real-time control loop unaffected by either mode.

# This is my first change

# RTOS-Based Multi-Task Telemetry System with DMA-Offloaded UART

A FreeRTOS firmware project on the STM32F207ZGT6 (Nucleo-F207ZG) that measures, with real hardware data, how much CPU time DMA saves over polling-based UART communication — while a real-time control task runs concurrently and its timing is independently verified to stay unaffected either way.

## Objective

Most tutorials claim "DMA frees the CPU" without ever measuring it. This project builds a system where that claim can be tested directly on hardware:

- A **real-time control task** with a hard 500µs deadline runs at the highest priority, simulating something like a motor-control or actuator loop.
- A **sensor task** samples data every 10ms and hands it off through a queue.
- A **UART task** transmits that data — implemented two ways, toggled by a single `#define`, so the *only* variable that changes between test runs is polling vs. DMA.
- A **monitor task** timestamps everything and reports live statistics back over the same UART link.

The goal was to answer two questions with numbers, not assumptions:
1. How much CPU time does polling-mode UART actually cost, and how much does DMA save?
2. Does offloading UART to DMA change anything for a task that has nothing to do with UART at all?

## System Architecture

| Task | Priority | Role |
|---|---|---|
| **Control Task** | `osPriorityRealtime` (highest) | Woken every 500µs by a hardware timer (TIM3) interrupt via task notification. Toggles an LED (simulated actuator) and logs its own timing jitter. Never busy-waits — fully blocks between cycles. |
| **Sensor Task** | `osPriorityAboveNormal` | Reads the STM32's internal temperature sensor via ADC1 every 10ms, packages a timestamped packet, and pushes it into a FreeRTOS queue. Never touches UART directly. |
| **UART Task** | `osPriorityNormal` | Blocks on the queue; transmits each packet over USART3. Built two ways — `HAL_UART_Transmit` (polling) or `HAL_UART_Transmit_DMA` (DMA) — selected by one compile-time flag. |
| **Monitor Task** | `osPriorityLow` (lowest) | Once per second, computes CPU busy time and control-loop jitter statistics from hardware-timer timestamps, and prints a report over UART. |

Sensor data and UART transmission are decoupled through a queue so a slow UART never stalls sampling. A binary semaphore protects the shared UART peripheral, since both the UART task and the monitor task write to it.

## What "DMA = 0" and "DMA = 1" mean

The project has one line in `main.c`:

```c
#define USE_DMA_UART   1   /* 1 = DMA mode, 0 = polling mode */
```

This single flag controls how the UART Task sends every packet:

- **`USE_DMA_UART = 0` (Polling mode):** `HAL_UART_Transmit()` is called. The CPU sits in a busy-loop, doing nothing else, for the entire time it takes to physically clock every bit out over the wire.
- **`USE_DMA_UART = 1` (DMA mode):** `HAL_UART_Transmit_DMA()` is called. The CPU only spends a few microseconds configuring the DMA controller's registers, then immediately returns to do other work. The DMA hardware clocks the bytes out in the background, independent of the CPU, and raises an interrupt only when the whole transfer is finished.

Everything else in the firmware — tasks, priorities, queue, timing instrumentation — is identical in both modes. This is deliberate: it isolates UART transmission method as the only variable, so the measured difference in CPU load can be attributed to DMA vs. polling and nothing else.

## Parameters measured, and how

| Parameter | What it means | How it was measured | Where in code |
|---|---|---|---|
| **UART busy time (`uart_busy`)** | The fraction of each 1-second window the CPU spent actively inside a UART transmit call | A free-running 1µs-resolution hardware timer (TIM2) is read immediately before and after every `HAL_UART_Transmit`/`_DMA` call; the elapsed microseconds are accumulated and converted to a percentage each reporting window | `StartUartTask`, `StartMonitorTask` |
| **Control-loop jitter (`ctrl_us` min/avg/max)** | How close the control task's actual wake-up period is to its 500µs target, and how much it varies | Same TIM2 timer, timestamped at the start of every control-task cycle; the delta between consecutive timestamps is recorded, and min/avg/max are tracked per reporting window | `StartControlTask`, `StartMonitorTask` |
| **Packets per second (`pkts`)** | Sensor throughput actually delivered over UART | Incremented once per successful transmit call in the UART Task, reset every reporting window | `StartUartTask` |
| **Reporting period (`period_actual`)** | Sanity check on the monitor task's own timing, to confirm it isn't itself being delayed | `HAL_GetTick()` delta between consecutive monitor reports | `StartMonitorTask` |
| **Temperature (`TEMP`, °C)** | The board's internal die temperature, computed from the raw 12-bit ADC reading | Raw ADC count converted to sense voltage (`V_SENSE = raw × VDDA / 4095`), then to °C using the STM32F2 datasheet formula `Temp = (V_SENSE − V25) / Avg_Slope + 25`, with the factory-typical constants `V25 = 0.76V`, `Avg_Slope = 2.5mV/°C`. Fixed-point integer math throughout — one decimal place, no float dependency. | `StartSensorTask` |

Every packet is printed as it's sent, and the monitor's summary is printed once per second, interleaved in the same stream, e.g.:

```
SEQ:43900,T:439004ms,TEMP:28.2C
SEQ:43901,T:439014ms,TEMP:29.0C
[STATS] mode=DMA period_actual=1010ms uart_busy=0.04% pkts=100 ctrl_us(min/avg/max)=500/500/500
SEQ:43902,T:439024ms,TEMP:27.8C
SEQ:43903,T:439034ms,TEMP:28.2C
```

## Results — measured on real hardware, 60-second sustained runs

| Metric | Polling (`USE_DMA_UART=0`) | DMA (`USE_DMA_UART=1`) |
|---|---|---|
| UART CPU utilization | 22.4% – 28.4% | 0.04% – 0.05% |
| Control-loop jitter (min/avg/max) | 496–500 / 500 / 500–504 µs | 494–500 / 500 / 500–506 µs |
| Packets/sec sustained | 100 | 100 |

**Reducing UART CPU load from ~22–28% to ~0.04% is roughly a 99.8% reduction** — the CPU that would otherwise be stuck busy-waiting on UART bytes is completely free for other work under DMA.

**Equally important: the control task's jitter stayed at ~500µs ± 6µs in both modes.** This is not a coincidence — it's the intended result of the priority design. The control task is highest priority and interrupt-driven, so it structurally cannot be blocked by a lower-priority task, whether that task is busy-waiting (polling) or not. This confirms the RTOS priority scheme is doing its job correctly: DMA reduces CPU *load*, but the real-time task was never at risk from UART mode in the first place, because it sits above it in priority.

## Why RTOS, and why this specific architecture

A single bare-metal loop can't simultaneously guarantee a 500µs deadline, service variable-length UART writes, and sample sensors on schedule — any one blocking operation would delay all the others. FreeRTOS provides:

- **Preemptive priority scheduling**, so the control task's deadline is protected by construction, not by hoping nothing else takes too long.
- **Queue-based decoupling**, so a slow or busy UART link never stalls sensor sampling.
- **A scheduler that can be instrumented** — the idle-hook and hardware-timer measurements used throughout this project only exist because there's a scheduler to measure against.

## Why DMA, in one sentence

DMA moves the *mechanical* work of clocking bits out of the CPU and into dedicated hardware, so the CPU's job shrinks from "wait for every byte" to "set up the transfer and move on" — the ~24% → ~0.04% measurement above is what that shrinkage looks like in practice.

## Hardware & Tools

- **MCU:** STM32F207ZGT6 (ARM Cortex-M3 @ 120MHz)
- **Board:** NUCLEO-F207ZG
- **RTOS:** FreeRTOS (CMSIS-RTOS2 wrapper)
- **Peripherals used:** USART3 (+ DMA1), TIM2 (1µs free-running timer), TIM3 (500µs periodic interrupt), ADC1 (internal temperature sensor, converted to °C), GPIO (status LED)
- **Toolchain:** STM32CubeMX, STM32CubeIDE
- **Terminal:** PuTTY, 115200 baud, 8N1

## Challenges & Debugging

Getting this running on real hardware surfaced several real bugs, each a useful lesson:

- **Invalid PLL configuration.** An out-of-datasheet-spec PLLM/PLLN combination let the PLL lock at ~38.4MHz instead of the intended 120MHz. HAL's baud-rate math trusted the *configured* values rather than the *actual* electrical frequency, corrupting UART bit timing. Diagnosed by sweeping PuTTY's baud rate until output became readable, then working the ratio back to the true clock speed.
- **Missing NVIC interrupt enable.** `HAL_NVIC_SetPriority()` was called for TIM3 without the separate, equally required `HAL_NVIC_EnableIRQ()` call — the interrupt was armed at the peripheral level but masked at the NVIC, so it never reached the CPU. Found via direct register inspection (`CR1`, `DIER`) confirming the timer was healthy, followed by breakpoint tracing to confirm the ISR was never entered.
- **ISR-unsafe RTOS call causing a deadlock.** A mutex released from inside a DMA completion interrupt (`osMutexRelease`) is not a valid ISR-safe operation in this RTOS configuration, and silently deadlocked the system after one transmission. Replaced with a binary semaphore released via the proper ISR-safe API (`xSemaphoreGiveFromISR` + `portYIELD_FROM_ISR`).
- **Missing GPIO alternate-function configuration.** USART3's peripheral registers were configured correctly, but the physical TX/RX pins were never switched into UART alternate-function mode, leaving them electrically floating. Diagnosed by testing whether *any* PuTTY baud rate produced readable output (none did) — ruling out a clock issue and pointing at the pin level instead.
- **Wrong sensor calibration constants.** The temperature conversion initially used `V25`/`Avg_Slope` values sourced for the STM32F1 series, producing physically impossible ~180°C readings. Diagnosed by converting the raw ADC count back to millivolts by hand and noticing it matched the *correct* family's V25 reference almost exactly — confirming the ADC and math pipeline were fine, and the constants were the actual bug. Corrected using the STM32F2-specific datasheet values (`V25 = 0.76V`, `Avg_Slope = 2.5mV/°C`), after which readings settled into a physically plausible ~27–29°C range consistent with board self-heating at room temperature.

## Repository Structure

```
Core/
  Inc/           # Header files (main.h, FreeRTOSConfig.h, etc.)
  Src/           # main.c, freertos.c, peripheral init files
Drivers/         # STM32 HAL and CMSIS
Middlewares/     # FreeRTOS kernel
<project>.ioc    # STM32CubeMX configuration file
results/         # Captured PuTTY output from benchmark runs
```