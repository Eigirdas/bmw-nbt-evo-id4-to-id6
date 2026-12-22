# 01 - Preparation

[Back to README](../README.md)

## Introduction

This guide documents the preparation required to convert
an NBT Evo ID4 head unit to ID5 and subsequently ID6 Light.

The procedure is based on a successfully converted
2016 BMW F31 with an original 2 GB NBT Evo head unit.

## 1. Required software

Before starting, obtain the following:

| Software | Version |
|---|---|
| E-Sys for flashing | 3.27.1 |
| E-Sys for coding | 3.40.2 |
| Programming dataset | March 2018 ID5 |
| Coding dataset | PSdZData Lite 4.57.30 |
| FDL editor | OpenLauncher |
| Diagnostics | ISTA |
| Archive extraction | 7-Zip |

For the initial firmware flash, we will only use
E-Sys 3.27.1 and the March 2018 programming dataset.

The remaining tools will be used after flashing.

See the main README for information about the planned
PSdZData Extractor.

## 2. Required hardware

- Windows laptop
- BMW ENET cable
- Suitable automotive programming power supply
- Laptop charger
- Compatible NBT Evo head unit
- Wi-Fi antenna for wireless CarPlay

Use a regulated automotive programming supply rated for the vehicle and its sustained programming load, following the equipment manufacturer’s instructions. A trickle charger is not a substitute. For full-vehicle programming, a regulated 70–100 A class supply is a common starting point, not a universal minimum; follow the vehicle and supply manufacturer’s requirements. The exact model and current rating used in this case were not recorded. Verify exact HWEL, bootloader, display, region, dataset compatibility and a recovery plan before starting.

## 3. Prepare the programming dataset

Extract the compatible March 2018 programming dataset.

For this tutorial, we will use the following directory:

```text
C:\BMW\PSdZ_2018\psdzdata
```

The psdzdata folder must contain the programming files
and associated metadata.

PSdZData Lite is not sufficient for firmware flashing.

Do not combine the older programming dataset with
newer PSdZData versions.

## 4. Configure E-Sys

1. Open E-Sys 3.27.1.
2. Open Options > Settings.
3. Locate the Data and PSdZ-Data path settings.
4. Configure them to use the programming dataset root:

```text
C:\BMW\PSdZ_2018
```

Use the parent directory containing psdzdata.

Do not select the psdzdata subdirectory itself if E-Sys
automatically appends psdzdata to the configured path.

5. Save the settings.
6. Restart E-Sys.

## 5. Prepare the vehicle

1. Park the vehicle in a safe location.
2. Connect a suitable automotive programming power supply.
3. Connect the laptop charger.
4. Disable automatic laptop sleep and hibernation.
5. Connect the ENET cable to the vehicle and laptop.
6. Switch the vehicle ignition on.
7. Keep the engine off.
8. Close ISTA and other diagnostic applications.

Maintain stable vehicle power throughout programming.

## 6. Connect E-Sys to the vehicle

1. Open E-Sys 3.27.1.
2. Click the Connect button in the upper toolbar.
3. Select the appropriate F020 connection target.

For our March 2018 programming dataset, the project was:

```text
F020_18_03_520_V_004_003_000
```

Do not select the DIRECT target for this vehicle workflow.

4. Select Connection via VIN if the vehicle is discovered.

Alternatively, use Connection via Gateway URL with the
vehicle's actual diagnostic gateway address.

Example:

```text
tcp://169.254.104.100:6801
```

The IP address above is an example from our tested vehicle.
Your vehicle may use a different address.

5. Click Connect.

### Expected result

E-Sys establishes a connection and displays a successful
connection message.

The connection status should also be visible in the
bottom-right area of E-Sys.

If E-Sys cannot connect, resolve the connection problem
before continuing.

## 7. Create a backup directory

Open Windows PowerShell and run:

```powershell
New-Item -ItemType Directory -Force -Path "C:\BMW\Vehicle_Backups\Original_ID4"
```

We will store the original vehicle information here.

Keep these files private.

## 8. Read and save the original FA

The FA (Vehicle Order) contains the original vehicle
configuration and equipment information.

1. In E-Sys, select Expert Mode on the left.
2. Open Coding.
3. In the Vehicle Order section, click Read.
4. Click Save.
5. Save the FA as:

```text
C:\BMW\Vehicle_Backups\Original_ID4\FA_original.xml
```

6. Right-click the loaded FA.
7. Select Activate FA.

### Expected result

The original FA is loaded and activated.

The saved FA_original.xml file will be used during
subsequent programming and coding operations.

Do not modify or overwrite this original backup.

## 9. Read and save the original SVT

The SVT contains information about the control units
and their installed hardware and software.

Remain in Expert Mode > Coding.

1. In the SVT Actual section, click Read ECU.
2. Wait for the control unit list to populate.
3. Click Save in the SVT Actual section.
4. Save the file as:

```text
C:\BMW\Vehicle_Backups\Original_ID4\SVT_actual_original.xml
```

### Expected result

The control unit list should contain HU_NBT2.

Expand HU_NBT2 to display its installed hardware,
firmware and coding identifiers.

## 10. Identify the head unit

Expand HU_NBT2 in the control unit list.

For the vehicle used in this tutorial, the original
identifiers were:

| Component | Original identifier |
|---|---|
| ECU | HU_NBT2 |
| Diagnostic address | 0x63 |
| HWEL | 000022E3_001_002_003 |
| BTLD | 00001FFD_001_056_001 |
| CAFD | 00001EF6_006_025_106 |
| RAM | 2 GB |

The original shipment I-Step was:

```text
F020-16-03-504
```

If your hardware identifier differs, do not assume that
the same firmware target is compatible.

Check the compatibility information before proceeding.

## 11. Back up the original CAFD coding

Remain in Expert Mode > Coding.

1. Expand HU_NBT2.
2. Locate the CAFD entry.
3. Right-click the CAFD.
4. Select Read Coding Data.
5. Wait for the operation to finish.

### Expected result

E-Sys reports a successful coding data read and generates
an NCD file.

For our original head unit, the file was:

```text
CAFD_00001EF6_006_025_106.ncd
```

Locate the generated NCD file in the configured
E-Sys coding data directory.

This is normally located under the CAF directory
of the configured data root.

Copy the NCD file into:

```text
C:\BMW\Vehicle_Backups\Original_ID4
```

Do not edit the original backup.

## 12. Record the original integration levels

1. Open Expert Mode > VCM.
2. Locate the I-Steps section.
3. Read the vehicle integration levels.
4. Record the shipment, current and last I-Steps.

Our tested vehicle reported:

| Integration level | Value |
|---|---|
| Shipment | F020-16-03-504 |
| Current | F020-25-07-520 |
| Last | F020-17-11-540 |

Your values may differ.

The current vehicle integration level does not necessarily
represent the firmware installed in the head unit.

## 13. Back up available FSC data

Before programming, preserve the available original
feature activation data.

1. Open Expert Mode > FSC Extended.
2. Enter diagnostic address 0x63.
3. Click Identify.
4. Use GetStatus to record the available FSC applications
   and their acceptance statuses.
5. Use GetFSC with the corresponding application number
   and upgrade index to export available FSC data.
6. Save the exported files in the original backup directory.

The available FSC applications vary between vehicles.

Do not import, replace or deactivate FSC data during
this preparation step.

An FSC export alone is not a complete head unit backup
and does not guarantee that all features can be restored.

## 14. Confirm coding and activation requirements

Confirm coding authorisation and feature entitlements before flashing. Obtaining them is outside the scope of this guide. If either is unavailable, stop.

## 15. Final preparation checklist

Before continuing, confirm the following:

- [ ] E-Sys 3.27.1 is installed.
- [ ] Compatible March 2018 programming data is configured.
- [ ] ENET connection is working.
- [ ] Vehicle programming power supply is connected.
- [ ] Laptop is connected to its charger.
- [ ] Original FA is saved.
- [ ] Original SVT is saved.
- [ ] Original CAFD/NCD is saved.
- [ ] Original integration levels are recorded.
- [ ] Available FSC data is backed up.
- [ ] Head unit hardware compatibility is established.
- [ ] Coding and activation requirements are understood.

Your backup directory should contain at least:

```text
Original_ID4/
    FA_original.xml
    SVT_actual_original.xml
    CAFD_00001EF6_006_025_106.ncd
```

Available FSC exports should also be preserved.

## Next step

[02 - Firmware Flashing](02-firmware-flashing.md)

We will generate the target SVT and TAL, verify the
programming files and flash the NBT Evo head unit.

No firmware or vehicle coding has been modified
during this preparation guide.

## Optional SSH tool

Bavarian SSH Client for Windows:

https://ssh.bavarian-aa.uk/

Required for the fullscreen CarPlay fix and
optional SSH-based customisations.

SSH access may need to be enabled again after
restarting the head unit.

## Software download references

| Software | Tested version | Source |
|---|---|---|
| OpenLauncher | 3.0.1 (reference release; exact tested version unconfirmed) | [OpenLauncher](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.0.1) |
| Bavarian SSH Client | Windows | [Official website](https://ssh.bavarian-aa.uk/) |
| WSL Ubuntu | 22.04 | [Microsoft installation guide](https://learn.microsoft.com/en-us/windows/wsl/install) |
| 7-Zip | Windows x64 | [Official website](https://www.7-zip.org/) |
| iDriveDeck | 0.8.1 | [GitHub releases](https://github.com/inotbarnacle/ID6_apps_prerelease/releases) |

### Proprietary BMW software

The following software and data must be obtained
through appropriate authorised sources:

- E-Sys 3.27.1
- E-Sys 3.40.2
- March 2018 programming PSdZData
- PSdZData Lite 4.57.30
- ISTA
- Legitimate coding authorisation and feature entitlements

Community discussions and technical references:

- https://www.bimmerpost.com/

This repository does not redistribute proprietary
software, firmware or activation packages.

### Installing WSL Ubuntu

If WSL is not already installed, open PowerShell
as Administrator and run:

```powershell
wsl --install -d Ubuntu-22.04
```

Restart Windows if requested and complete the
Ubuntu initial setup.

Inside Ubuntu, install the SSH client if required:

```bash
sudo apt update
sudo apt install openssh-client
```

WSL is only required for the documented optional
SSH-based modifications.
