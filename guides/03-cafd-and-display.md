# 03 - CAFD Installation and VO Coding

[Back to README](../README.md) |
[Previous: Firmware Flashing](02-firmware-flashing.md)

## Introduction

After successfully flashing ID5 firmware, the head
unit requires compatible coding data and coding
authorisation.

This guide documents the reconstructed VO coding
and authorisation procedure.

The uninterrupted activation sequence is based on
the tutorial followed during our conversion.
Our actual conversion also required firmware recovery
after an activation attempt.

Recovery is documented separately.

## 1. Load the original FA

After completing the firmware flash:

1. Open Expert Mode > Coding.
2. Click Load FA.
3. Select FA_original.xml.
4. Click Edit.

## 2. Change the production date

1. Expand the FA tree.
2. Locate ZEITKRITERIUM.
3. Change the value to 0717.
4. Click Save.
5. Save the modified FA as:

```text
C:\BMW\Vehicle_Backups\Original_ID4\FA_ID6_0717.xml
```

6. Click the left-facing back arrow.
7. Click Yes when prompted.
8. Right-click the FA.
9. Select Activate FA.

Do not overwrite FA_original.xml.

Do not write the modified FA permanently to the
vehicle's VCM.

## 3. Assign the CAFD

1. Click Read ECU.
2. Locate HU_NBT2.
3. Highlight HU_NBT2.
4. Click Detect CAF for SWE.
5. Select the compatible entry associated with
   F020-18-03-520 and CAFD version 006_031_014.
6. Confirm the selection.

The assigned CAFD should be:

```text
CAFD_00001EF6_006_031_014
```

## 4. Attempt VO coding

1. Highlight the parent HU_NBT2 entry again.
2. Click Code on the right-hand side.
3. Wait for the coding operation to finish.

In our conversion, the initial VO coding attempt
failed because of a coding restriction.

If coding succeeds and the CAFD can be read,
an additional coding unlock may not be necessary.

If coding fails, inspect the error before continuing.

## 5. Disconnect E-Sys

If the coding restriction requires authorisation:

1. Click Disconnect in the E-Sys upper toolbar.
2. Minimise E-Sys.

Do not close the application.

Keep the ENET cable connected and maintain stable
vehicle power.

## 6. Open Feature Installer

1. Launch Feature Installer.
2. Click Identify.
3. Wait for the head unit to be identified.
4. Enter your authorised activation code.
5. Confirm that the package is compatible with
   the installed firmware and intended operation.
6. Click Start.
7. Wait for the installation to finish.

The intended purpose at this stage is to resolve
the coding authorisation restriction.

Coding authorisation and CarPlay feature activation
are separate requirements, although third-party
packages may combine them.

This repository does not distribute activation codes
or proprietary activation packages.

## 7. Return to E-Sys

After Feature Installer finishes:

1. Return to the minimised E-Sys window.
2. Reconnect to the vehicle.
3. Click Read ECU.
4. Confirm that HU_NBT2 still reports the expected
   ID5 firmware identifiers.
5. Confirm that the correct CAFD is assigned.

If the firmware identifiers have become unknown
or inconsistent, stop and consult the recovery guide.

Do not attempt repeated coding or activation.

## 8. Complete VO coding

1. Confirm that FA_ID6_0717.xml is active.
2. Highlight HU_NBT2.
3. Click Code on the right-hand side.
4. Wait for the operation to finish.

E-Sys may report messages containing C206 or C207.

Review the operation result rather than treating
these message identifiers alone as proof of success.

## 9. Verify the CAFD

1. Click Read ECU.
2. Expand HU_NBT2.
3. Locate CAFD_00001EF6_006_031_014.
4. Right-click the CAFD.
5. Select Read Coding Data.

The operation should complete without errors and
generate the corresponding NCD file.

Back up the newly generated coding data before
making any further modifications.

## 10. Prepare E-Sys for FDL coding

The initial firmware programming is complete.

For the remaining coding operations, we will use:

- E-Sys 3.40.2
- PSdZData Lite 4.57.30
- OpenLauncher

Extract the modern coding dataset into a separate
directory:

```text
C:\BMW\PSdZ_Modern\psdzdata
```

Open E-Sys 3.40.2 and configure Options > Settings.

Set the Data and PSdZ-Data paths to:

```text
C:\BMW\PSdZ_Modern
```

Restart E-Sys.

Do not use the older March 2018 programming dataset
with E-Sys 3.40.2 for this coding procedure.

Launch E-Sys through OpenLauncher to access
readable FDL parameter names.

## 11. Read the new coding data

1. Connect E-Sys to the vehicle using the F020 target.
2. Open Expert Mode > Coding.
3. Read the original FA.
4. Activate the FA.
5. Click Read ECU.
6. Expand HU_NBT2.
7. Right-click CAFD_00001EF6_006_031_014.
8. Select Read Coding Data.

Back up the generated NCD file before editing it.

## 12. Configure the original APIX1 display

Our tested vehicle used the original 8.8-inch
1280 x 480 APIX1 display.

1. Expand the CAFD entry under HU_NBT2.
2. Right-click the generated coding data.
3. Select Edit FDL.
4. Search for the following parameters:

| Parameter | Value |
|---|---|
| CID_APIX_MODE | APIX1 |
| CID_COLOR_DEPTH | 18 bit |
| CID_COM_MODE | SPI |
| DISPLAY_SIZE_RESOLUTION | 1280 x 480 |

These values are specific to our tested display.

If your vehicle has a different display, use the
settings appropriate for that hardware.

Save the modified coding data as:

```text
CAFD_display_fixed.ncd
```

Keep the original coding data unchanged.

## 13. Apply the modified NCD

Return to Expert Mode > Coding.

1. Locate HU_NBT2.
2. Right-click the parent CAFD entry.
3. Select New > FDL.
4. Select CAFD_display_fixed.ncd.
5. Highlight the newly attached FDL child entry.
6. Click Code NCD on the right-hand side.
7. Wait for coding to finish.

Our successful coding operation took approximately
22 seconds.

Use Code NCD rather than VO Code for this operation.

VO coding may overwrite the manually configured
display settings.

## 14. Verify the display

The original display should now show the iDrive
interface at the correct resolution.

If necessary, restart iDrive by holding the volume
button for approximately 30 seconds while parked.

Once the display is working:

1. Click Read ECU.
2. Read the HU_NBT2 coding data again.
3. Save a fresh backup as CAFD_ID5_WORKING.ncd.
4. Save SVT Actual as SVT_ID5_WORKING.xml.

These files record the working ID5 configuration.

No additional firmware flash is required to enable
ID6 Light.

## Next step

[04 - Enable ID6 Light](04-id6-light.md)

