# 02 - Firmware Flashing

![Firmware programming workflow](../assets/firmware-workflow.svg)


[Back to README](../README.md) |
[Previous: Preparation](01-preparation.md)

## Introduction

This guide describes the initial ID4 to ID5 firmware
conversion using E-Sys 3.27.1 and the March 2018
programming dataset.

The procedure is based on our successful conversion
of a 2 GB NBT Evo head unit in a 2016 BMW F31.

Complete Guide 01 before proceeding.

## 1. Required files

From your original vehicle backup:

- FA_original.xml
- SVT_actual_original.xml

From the ID4-to-ID5 programming package:

- SVT/SVT_SOLL_EU.xml

This tutorial uses the European firmware reference.

We will generate our own target SVT and TAL rather
than directly using the supplied newTAL.xml.

The reference XML and programming dataset are not supplied by this repository. Without a legitimately obtained compatible reference and independently verified target, this case study cannot be followed as a complete procedure. Do not substitute arbitrary XML or force hardware compatibility.

## 2. Open TAL Calculating

1. Open E-Sys 3.27.1.
2. Connect to the vehicle as described in Guide 01.
3. Select Expert Mode on the left.
4. Open TAL Calculating.

## 3. Prepare the target SVT

The following sequence reconstructs our successful
target preparation. The precise order of the initial
loading controls has not been independently reproduced.

1. Load FA_original.xml into the Vehicle Order section.
2. Activate the FA.
3. Load SVT_actual_original.xml into SVT Actual.
4. Load SVT_SOLL_EU.xml into SVT Soll.
5. Use HW-IDs from SVTactual to retain the original
   hardware identifiers.

For our tested vehicle:

| Setting | Value |
|---|---|
| Shipment I-Step | F020-16-03-504 |
| Target I-Step | F020-18-03-520 |
| Original HWEL | 000022E3_001_002_003 |

Do not substitute a different hardware identifier
just to make the TAL calculation succeed.

Save the prepared target SVT as:

```text
C:\BMW\Vehicle_Backups\Original_ID4\SVT_ID5_2018_EU_candidate.xml
```

## 4. Check the target firmware

Expand HU_NBT2 in the prepared target SVT.

For our tested conversion, the expected identifiers are:

| Component | Target |
|---|---|
| HWEL | 000022E3_001_002_003 |
| BTLD | 00001FFD_006_016_002 |
| SWFL | 006_016_002 |
| IBAD | 006_007_012 |
| CAFD | 00001EF6_006_031_014 |

The target should retain the original hardware.

Do not proceed if unexpected hardware replacements
or incompatible firmware versions are present.

Observed SWFL IDs (all version `006_016_002`): `00002718`, `00002719`, `0000271A`, `0000271C`, `0000271E`, `0000271F`, `00002720`, `00002722`, `00002723`, `00002727`. Observed IBAD IDs (all version `006_007_012`): `0000270B`, `0000270C`, `0000270D`, `00002710`. Compare complete identifiers, not just versions. Matching these identifiers is not proof of compatibility.

## 5. Generate the TAL

1. Click Calculate TAL.
2. Wait for the calculation to complete.
3. Save the generated TAL as:

```text
C:\BMW\Vehicle_Backups\Original_ID4\TAL_ID5_2018_candidate.xml
```

We now have the three files required for programming:

- TAL_ID5_2018_candidate.xml
- SVT_ID5_2018_EU_candidate.xml
- FA_original.xml

## 6. Open TAL Processing

1. Select Expert Mode > TAL Processing.
2. Load the following files into their respective fields:

| Field | File |
|---|---|
| TAL | TAL_ID5_2018_candidate.xml |
| SVT Target | SVT_ID5_2018_EU_candidate.xml |
| FA | FA_original.xml |

These files must correspond to your own vehicle
and compatible programming dataset.

## 7. Select programming operations

Deselect all programming operations first.

Locate HU_NBT2, diagnostic address 0x63.

Select only the following operations for HU_NBT2:

| Operation | Selected |
|---|---|
| blFlash | Yes |
| swDeploy | Yes |
| ibaDeploy | Yes |
| cdDeploy | No |
| hwInstall | No |
| hwDeinstall | No |

Leave all remaining operations and other control
units deselected.

Disable Update VCM after TAL execution.

We are programming the head unit only, not updating
the entire vehicle.

The operation selection above records one case only. Have the vehicle-specific TAL and dependencies independently reviewed; do not suppress required operations or proceed with unresolved warnings.

## 8. Check software availability

Click Check software availability.

E-Sys should confirm that all required programming
files are available.

If files are missing, do not start programming.

## 9. Start flashing

Before clicking Start, confirm that:

- The automotive programming power supply is connected.
- The laptop is connected to its charger.
- Only the intended HU_NBT2 operations are selected.
- All required software is available.

Click Start.

The head unit may restart several times during
programming. The display may temporarily go blank.

Do not disconnect ENET, switch off the ignition,
interrupt power or close E-Sys during programming.

Our initial firmware flash took 46 minutes and
15 seconds.

Allow ample time and uninterrupted power; the observed duration is not a deadline or timeout.

## 10. Programming result

Our initial flash ended with:

```text
FinishedWithWarnings [C207]
```

This message does not automatically mean that
programming has succeeded or failed.

Review the TAL execution log for failed or incomplete operations and programming dependency errors. Confirm that flash finalisation completed, then read the ECU inventory again as described below. Stop if identifiers are unknown, missing or inconsistent with the reviewed target; C207 alone is not a pass.

## 11. Verify the installed firmware

1. Return to Expert Mode > Coding.
2. Click Read ECU.
3. Expand HU_NBT2.

Confirm the expected firmware inventory:

| Component | Expected result |
|---|---|
| HWEL | Original hardware retained |
| BTLD | 006_016_002 |
| SWFL | 10 components, version 006_016_002 |
| IBAD | 4 components, version 006_007_012 |

The resulting firmware in our tested conversion was:

```text
NBTevo_N18032I
```

Save the new SVT Actual as:

```text
C:\BMW\Vehicle_Backups\Original_ID4\SVT_after_ID5_flash.xml
```

Keep this file. It records the successfully installed
ID5 firmware inventory.

## 12. Display and coding after flashing

The display may appear distorted, incorrectly scaled
or otherwise unusable after the firmware conversion.

The CAFD may also be missing.

These symptoms alone do not establish that the
firmware flash has failed.

If the firmware inventory is correct, continue to
the CAFD installation and coding guide.

Do not repeat the firmware flash unnecessarily.

## Next step

[03 - CAFD Installation and VO Coding](03-cafd-and-display.md)
