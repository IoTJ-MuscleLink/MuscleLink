# MuscleLink

**MuscleLink is a 32-channel surface electromyography (sEMG) wristband for recording muscle activity around the wrist.** A flexible array of 32 electrodes connects to a compact, circular controller that digitizes the signals, processes them on an STM32U5A5 microcontroller, and streams the data over Bluetooth Low Energy (BLE).

This repository contains the KiCad hardware designs for the controller and wristband, including schematics, PCB layouts, local component libraries, and controller 3D models.

## Hardware overview

Each electrode has its own signal path to the Intan RHD2132 analog front end. The controller reads digitized samples over SPI, processes them locally, and sends the results to the Nordic nRF52840 for wireless transmission.

```text
32 electrodes  ──►  RHD2132  ── SPI3 ──►  STM32U5A5  ── SPI1 ──►  nRF52840  ── BLE ──►  Receiver
```

### Electrode wristband

The flexible printed circuit (FPC) features 32 electrodes arranged in two rows, providing uniform circumferential coverage around the wrist. Each gold-plated brass electrode measures 8.6 mm × 4 mm. The gold plating helps maintain stable electrical contact and resist corrosion.

The prototype uses a 34 mm wide FPC with electrode-region lengths of 120 mm and 140 mm to accommodate different wrist circumferences.

Board-to-board connectors on the protruding FPC tabs secure the controller to the wristband and carry the electrode signals. Electrodes **E1 through E32** connect to **IN0 through IN31**, respectively.

**Electrode side**

![Two rows of electrode contacts on the flexible wristband](images/wristband-2e-top.png)

**Connector side**

![Wristband underside with board-to-board connectors on opposite tabs](images/wristband-2e-bottom.png)

### Controller

The controller integrates low-power components widely adopted in wearable biosensing systems. The prototype’s circular controller PCB measures 43 mm in diameter, comparable in size to a smartwatch.

| Component | Role |
| --- | --- |
| Intan RHD2132 (U7) | Provides low-noise amplification and digitization of biopotential signals across all 32 channels. |
| STMicroelectronics STM32U5A5ZJT6Q (U6) | Performs on-device signal processing and system control. |
| Nordic Semiconductor nRF52840 (U2) | Enables wireless data streaming via Bluetooth Low Energy (BLE). |

The STM32U5A5 MCU communicates with the analog front end (AFE) and the BLE SoC over separate SPI buses, using direct memory access (DMA) to reduce both MCU workload and power consumption.

This repository contains hardware files only.

| Front | Back |
| :---: | :---: |
| ![Controller with the STM32U5A5 and RHD2132](images/emg_board-top.png) | ![Controller with the nRF52840 and wristband connectors](images/emg_board-bottom.png) |

## Hardware specifications

| Parameter | Specification |
| --- | --- |
| Recording channels | 32 |
| Electrode array | 32 electrodes in two rows |
| Electrode size and material | 8.6 mm × 4 mm, gold-plated brass |
| Prototype FPC width | 34 mm |
| Electrode-region lengths | 120 mm and 140 mm |
| Prototype controller diameter | 43 mm |
| Acquisition interface | SPI3 between the RHD2132 and STM32U5A5 |
| Radio interface | SPI1 between the STM32U5A5 and nRF52840 |
| Wireless link | Bluetooth Low Energy |

## Repository structure

```text
controller/kicad/                       Controller project
└── lib/                                Symbols and footprints
    └── 3dmodels/                        Controller chip models
wristband/kicad/
├── lib/                                Shared wristband symbols and footprints
└── variants/wristband-2e/              Wristband project
    └── sheets/                         Electrode and connector schematics
images/                                 Board renders
```

## Getting started

Use **KiCad 10.0.5**. Clone the entire repository to preserve the relative paths to the local libraries and 3D models.

```sh
git clone https://github.com/IoTJ-MuscleLink/MuscleLink.git
```

Open either project in KiCad. To inspect a board in 3D, open its PCB layout and press **Alt+3**.

| Design | KiCad project | PCB layout |
| --- | --- | --- |
| Controller | [emg_board.kicad_pro](controller/kicad/emg_board.kicad_pro) | [Controller PCB](controller/kicad/emg_board.kicad_pcb) |
| Wristband | [wristband-2e.kicad_pro](wristband/kicad/variants/wristband-2e/wristband-2e.kicad_pro) | [Wristband PCB](wristband/kicad/variants/wristband-2e/wristband-2e.kicad_pcb) |
