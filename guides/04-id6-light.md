# 04 - Enable ID6 Light

[Back to README](../README.md) |
[Previous: CAFD and Display](03-cafd-and-display.md)

## Introduction

Once ID5 firmware is installed and the display is
working correctly, ID6 Light can be enabled through
FDL coding.

No additional firmware flash is required.

## 1. Open E-Sys

1. Launch E-Sys 3.40.2 through [OpenLauncher](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.0.1).
2. Connect to the vehicle using the F020 target.
3. Open Expert Mode > Coding.
4. Read FA.
5. Activate FA.
6. Click Read ECU.
7. Expand HU_NBT2.

## 2. Read coding data

1. Right-click CAFD_00001EF6_006_031_014.
2. Select Read Coding Data.
3. Copy the freshly generated NCD to a separate private backup directory before editing; do not overwrite it.
4. Expand the CAFD entry.
5. Right-click the generated FDL entry.
6. Select Edit FDL.

## 3. Enable ID6 Light

Search for the following parameter:

| Parameter | Value |
|---|---|
| HMI_ID_VERSION | id6_light |

The parameter is located in data group 3000.

Select id6_light and save the modified coding data.

ID6 Light is the interface used in our successful
2 GB NBT Evo conversion.

## 4. Apply the coding

Save a copy of the modified NCD as:

```text
CAFD_ID6_LIGHT.ncd
```

Return to Expert Mode > Coding.

1. Right-click the parent CAFD entry.
2. Select New > FDL.
3. Load CAFD_ID6_LIGHT.ncd.
4. Highlight the attached FDL entry.
5. Click Code NCD.
6. Wait for coding to finish.

## 5. Restart iDrive

While parked, hold the volume button for approximately
30 seconds until the head unit restarts.

Wait for the interface to load.

## Expected result

The ID6 Light interface should appear with the
tile-based main menu.

The installed firmware remains NBTevo_N18032I.

No additional firmware programming is necessary.

Read the coding data again and preserve a fresh
backup of the working configuration.

## Rollback

If the interface fails, stop and verify that the ECU is still accessible and the CAFD revision is unchanged. Restore the unmodified pre-change NCD using the same New > FDL / Code NCD workflow, then restart while parked and verify operation. If diagnostics are unavailable or the restore fails, seek qualified assistance rather than repeating flashes.

## Next step

[05 - Native Wireless Apple CarPlay](05-carplay-activation.md)
