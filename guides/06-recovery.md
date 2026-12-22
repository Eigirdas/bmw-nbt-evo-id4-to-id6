# 06 - Recovery and Troubleshooting

![Firmware recovery workflow](../assets/recovery-workflow.svg)


[Back to README](../README.md) |
[Previous: Fullscreen CarPlay](05-carplay-activation.md)

## Introduction

This guide is only required if something goes wrong
during the conversion.

If your head unit is working correctly, skip this guide.

The recovery procedure below is based on an actual
firmware recovery performed during our conversion.

## 1. What happened during our conversion?

Our initial ID4 to ID5 firmware flash was successful.

However, after running Feature Installer, the head
unit reported an inconsistent firmware inventory.

The display showed NO SIGNAL.

Reading ECU through E-Sys revealed several unknown
software identifiers:

```text
UNKN_FFFFFFFF_255_255_255
```

Some components also reported older firmware versions.

E-Sys reported an invalid programming dependency
error (C242).

Although Feature Installer reported successful
completion, the head unit was no longer reporting
a consistent firmware inventory.

The exact cause of this failure was not established.

Fortunately, the head unit remained accessible
through ENET and E-Sys.

This is a historical recovery case, not a generic unbricking recipe. Proceed only with matching hardware/bootloader, diagnostic access, a verified pre-failure target from the same unit, compatible files and an independently reviewed TAL. The operation selection was specific to this failure; do not omit required operations on other units.

## 2. Required recovery files

We used the following files:

| File | Purpose |
|---|---|
| FA_original.xml | Original vehicle order |
| SVT_after_ID5_flash.xml | Known-good ID5 firmware inventory |
| SVT_after_FeatureInstaller.xml | Damaged firmware inventory |

This is why saving SVT Actual immediately after
the initial successful firmware flash is important.

## 3. Save the damaged firmware inventory

1. Open E-Sys 3.27.1 with the March 2018 dataset.
2. Connect to the vehicle.
3. Open Expert Mode > Coding.
4. Click Read ECU.
5. Save SVT Actual as:

```text
SVT_after_FeatureInstaller.xml
```

Do not overwrite the previously saved successful
ID5 firmware inventory.

## 4. Generate the recovery TAL

Open Expert Mode > TAL Calculating.

Use the following inputs:

| Field | File |
|---|---|
| FA | FA_original.xml |
| SVT Actual | SVT_after_FeatureInstaller.xml |
| SVT Soll | SVT_after_ID5_flash.xml |

Activate the original FA and calculate a new TAL.

Save the generated TAL as:

```text
TAL_ID5_RECOVERY_review.xml
```

The objective is to restore the previously installed
working ID5 firmware, not to perform another upgrade.

## 5. Review the recovery TAL

Our recovery TAL targeted:

- 10 SWFL components, version 006_016_002
- 4 IBAD components, version 006_007_012

The original HWEL and installed ID5 bootloader
were retained.

The recovery did not require another bootloader flash.

If your bootloader or hardware identifiers differ
from the known-good inventory, do not blindly
follow this recovery procedure.

## 6. Open TAL Processing

Load the following files:

| Field | File |
|---|---|
| TAL | TAL_ID5_RECOVERY_review.xml |
| SVT Target | SVT_after_ID5_flash.xml |
| FA | FA_original.xml |

Deselect all programming operations.

Select only the following operations for HU_NBT2:

| Operation | Selected |
|---|---|
| blFlash | No |
| swDeploy | Yes |
| ibaDeploy | Yes |
| cdDeploy | No |
| hwInstall | No |
| hwDeinstall | No |

All other operations and control units remained
deselected in our recovery.

Disable Update VCM after TAL execution.

## 7. Start recovery

Ensure that stable programming power is connected.

Click Check software availability.

If all required files are available and the TAL
contains the expected recovery operations, click Start.

Do not interrupt programming.

Our recovery flash took 47 minutes and 24 seconds.

The operation ended with:

```text
FinishedWithWarnings [C207]
```

## 8. Verify the recovered firmware

Return to Expert Mode > Coding.

Click Read ECU and expand HU_NBT2.

Our recovered firmware inventory contained:

| Component | Expected result |
|---|---|
| HWEL | 000022E3_001_002_003 |
| BTLD | 00001FFD_006_016_002 |
| SWFL | 10 components, version 006_016_002 |
| IBAD | 4 components, version 006_007_012 |

The unknown software identifiers were no longer
present.

Save the recovered SVT Actual as:

```text
SVT_after_ID5_recovery.xml
```

## 9. Restore coding

After recovery, the CAFD may still be missing
and the display may remain blank.

Return to Guide 03 to assign the correct CAFD
and restore coding.

Check the existing coding and feature authorisation
before applying any additional activation package.

In our conversion, we were able to complete CAFD
coding after recovery without repeating the
Feature Installer operation.

We then restored the original APIX1 display,
enabled ID6 Light and configured wireless CarPlay.

## 10. Common troubleshooting

| Symptom | Recommended action |
|---|---|
| Missing CAFD after flashing | Follow Guide 03 |
| Distorted or blank display with correct firmware | Check CAFD and display configuration |
| VO coding rejected | Check coding authorisation |
| C155 or C157 EST errors | Use the modern coding setup from Guide 03 |
| Unknown SWFL identifiers after activation | Inspect firmware inventory and recovery TAL |
| C242 programming dependency error | Investigate inconsistent firmware identifiers |
| White rectangle in CarPlay | Follow the fullscreen fix in Guide 05 |

## 11. Final diagnostics

After completing the conversion, perform a vehicle
diagnostic scan using ISTA.

Our vehicle initially reported numerous historical
communication faults following programming.

After reviewing and clearing the fault memory,
the engine warning light disappeared.

One display-related fault remained:

```text
B7F8CA - CID version not compatible
```

The original APIX1 display continued to function.

This fault may be related to the combination of
older display hardware and newer head unit firmware.
Its exact cause was not independently established.

Do not assume that every remaining fault is harmless.

Investigate active faults and verify normal vehicle
operation before returning the vehicle to service.

Before returning the vehicle to service, verify audio, warning chimes, parking sensors, reversing cameras, Bluetooth, iDrive controls, navigation and connected features where equipped, and all other affected functions. Investigate active faults and obtain qualified assessment if any safety-related function or warning is abnormal. Clearing fault memory is not proof of repair.

## Recovery limitations

This recovery was successful because our head unit
remained accessible through diagnostics and retained
its expected hardware and bootloader identifiers.

It is not a universal recovery procedure for every
bricked NBT Evo head unit.

## Further reading

- [CAFD and display configuration](03-cafd-and-display.md)
- [Fullscreen wireless CarPlay](05-carplay-activation.md)
- [Optional customisations](07-customisations.md)
