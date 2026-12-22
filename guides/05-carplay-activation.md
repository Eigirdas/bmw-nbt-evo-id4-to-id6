# 05 - Native Fullscreen Wireless Apple CarPlay

![Fullscreen CarPlay white rectangle fix](../assets/fullscreen-fix.svg)


[Back to README](../README.md) |
[Previous: ID6 Light](04-id6-light.md)

## Introduction

This guide enables native fullscreen wireless Apple
CarPlay on the converted NBT Evo head unit.

No external MMI box or additional firmware flash
is required for our tested configuration.

## 1. Requirements

- Working ID5 or ID6 Light firmware
- Compatible Wi-Fi hardware and antenna
- Valid CarPlay feature authorisation
- E-Sys 3.40.2
- OpenLauncher
- Compatible modern PSdZData Lite

Our tested firmware was NBTevo_N18032I, running
on an original 2 GB NBT Evo head unit with an
8.8-inch 1280 x 480 APIX1 display.

## 2. Confirm CarPlay authorisation

Confirm legitimate CarPlay entitlement before coding. An accepted FSC status alone does not establish a lawful licence. Do not use this guide to bypass feature licensing.

To check the existing feature status:

1. Open Expert Mode > FSC Extended.
2. Enter diagnostic address 0x63.
3. Click Identify.
4. Use GetStatus.

The CarPlay application identifier is 0x143.

In our working configuration, its FSC status
was accepted.

If CarPlay authorisation is missing or rejected,
resolve the licensing requirement before continuing.

FDL coding alone does not provide a valid
CarPlay feature licence.

## 3. Open the FDL editor

1. Launch E-Sys 3.40.2 through [OpenLauncher](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.0.1).
2. Connect to the vehicle.
3. Open Expert Mode > Coding.
4. Click Read FA.
5. Activate FA.
6. Click Read ECU.
7. Expand HU_NBT2.
8. Right-click the CAFD.
9. Select Read Coding Data.
10. Back up the generated NCD file.
11. Expand the CAFD.
12. Right-click the FDL entry.
13. Select Edit FDL.

## 4. Enable fullscreen CarPlay

Locate the following data group:

```text
3004 SYSTEM_EINSTELLUNGEN
```

Configure these four parameters:

| Parameter | Value |
|---|---|
| CARPLAY_SWT | aktiv |
| WLAN_STATUS | aktiv |
| WLAN_WIFI_DIRECT | aktiv |
| CARPLAY_FULLSCREEN | aktiv |

Leave WLAN_AP unchanged.

In our tested configuration, WLAN_AP was nicht_aktiv.

If you prefer the original split-screen CarPlay
layout, leave CARPLAY_FULLSCREEN set to nicht_aktiv.

Do not modify unrelated Wi-Fi, Bluetooth or
Apple connectivity parameters.

Save the modified NCD as:

```text
CAFD_CARPLAY_FULLSCREEN.ncd
```

## 5. Apply the coding

Return to Expert Mode > Coding.

1. Right-click the parent CAFD entry.
2. Select New > FDL.
3. Load CAFD_CARPLAY_FULLSCREEN.ncd.
4. Highlight the attached FDL entry.
5. Click Code NCD.
6. Wait for coding to finish.

## 6. Restart iDrive

While parked, hold the volume button for
approximately 30 seconds.

Wait for the head unit to restart.

In our conversion, the Apple CarPlay option
appeared only after restarting iDrive.

## 7. Connect your iPhone

1. Enable Bluetooth and Wi-Fi on your iPhone.
2. Open Communication in iDrive.
3. Open Manage mobile devices.
4. Select Connect new device.
5. Select Apple CarPlay.
6. Select the BMW connection on your iPhone.
7. Confirm the pairing requests.

The exact menu wording may vary with language
and firmware version.

## 8. Verify fullscreen CarPlay

Apple CarPlay should now connect wirelessly.

Confirm that:

- CarPlay connects successfully.
- Audio works correctly.
- The iDrive controller works.
- CarPlay occupies the selected layout (fullscreen or split-screen).

If split-screen was selected and works, or fullscreen works, skip the troubleshooting
section below and proceed to Final verification.

### White rectangle on the right side?

On some older firmware versions, enabling
CARPLAY_FULLSCREEN through FDL coding may
expand the CarPlay container without expanding
the actual CarPlay video output.

This results in a white or blank rectangle
on the right side of the display.

We experienced this exact issue on NBTevo_N18032I.

**[FIX HERE - White rectangle on fullscreen CarPlay](#9-fix-white-rectangle-on-fullscreen-carplay)**

Do not reflash the head unit or purchase another
activation package solely because of this symptom.

This configuration edit is not an activation method. Proceed only with authorised SSH access; stop if access requires bypassing a protection measure.

## 9. Fix white rectangle on fullscreen CarPlay

### Overview

On our tested firmware, the CarPlay service was
still configured to output an 800 x 480 image,
even though fullscreen mode had been enabled.

The solution was to modify the active CarPlay
configuration file to use the full 1280 x 480
display resolution.

This fix was successfully tested on:

| Component | Version |
|---|---|
| Firmware | NBTevo_N18032I |
| Display | 8.8-inch APIX1 |
| Resolution | 1280 x 480 |
| HMI | ID6 Light |

Do not blindly apply these dimensions to a
different display resolution.

### 9.1 Required tools

- ENET cable
- Bavarian SSH Client or another authorised
  compatible SSH access method
- WSL Ubuntu with OpenSSH

Download Bavarian SSH Client for Windows from:

https://ssh.bavarian-aa.uk/

Extract the downloaded ZIP archive and launch
the application.

Only the Enable SSH function is required.
There is no need to install or pair NBTApps.

The procedure below uses WSL Ubuntu.

No additional CarPlay plugin or persistent
startup modification is required.

### 9.2 Enable SSH access

1. Keep the vehicle parked with stable power.
2. Disconnect the E-Sys diagnostic session.
3. Open Bavarian SSH Client.
4. Enter the vehicle gateway IP if required.
5. Click Enable SSH.
6. Wait for the client to discover the head unit.
7. Record the discovered head unit IP address.

In our conversion, the discovered IP was:

```text
169.254.199.99
```

Your head unit may have a different IP address.

Do not confuse the head unit IP with the
vehicle diagnostic gateway IP.

### 9.3 Connect using WSL

Open Ubuntu through WSL.

Create a working directory:

```bash
workdir=$(mktemp -d "$HOME/nbt-carplay.XXXXXXXX")
cd "$workdir"
```

Set the discovered head unit IP:

```bash
HU_IP=169.254.199.99 # Example only; replace with verified head unit IP
```

Create a reusable SSH function:

```bash
hu_ssh() {
    ssh -T \
        -o HostKeyAlgorithms=+ssh-rsa \
        -o MACs=+hmac-sha1 \
        "root@$HU_IP" "$@"
}
```

Test the connection:

```bash
hu_ssh 'uname -n'
```

Enter the authorised SSH password for your unit
when prompted.

Our connection returned:

```text
hu-jacinto
```

The legacy SSH options are required by the older
SSH server used on our tested head unit.

Use this connection only on your local ENET network.

### 9.4 Download the active CarPlay configuration

Run:

```bash
hu_ssh 'on -f hu-omap cat /var/opt/conn/carplay/carplay.ini' > carplay-original.ini
```

Inspect the relevant values:

```bash
grep -E '^(Width|Height|PhysicalWidth|VideoURL)=' carplay-original.ini
```

Our original configuration contained:

```ini
Width=800
Height=480
PhysicalWidth=131
VideoURL=screen:/any?winid=1280&nodstviewport=0&dstx=0&dsty=0&dstw=800&dsth=480
```

Confirm that the file is valid and matches the
expected configuration before continuing.

If your values differ, investigate the correct
dimensions for your display instead of applying
the following commands blindly.

### 9.5 Create the fullscreen configuration

Run:

```bash
sed \
    -e 's/^Width=800$/Width=1280/' \
    -e 's/^PhysicalWidth=131$/PhysicalWidth=208/' \
    -e 's/dstw=800&/dstw=1280\&/' \
    carplay-original.ini > carplay-wide.ini
```

This changes only three values:

| Setting | Original | Fullscreen |
|---|---|---|
| Width | 800 | 1280 |
| PhysicalWidth | 131 | 208 |
| dstw | 800 | 1280 |

Height remains 480. `PhysicalWidth` is the configured physical width in millimetres. The value 208 is the widescreen profile used for the tested 1280 × 480 display, not a universal setting for other displays.

Review the changes:

```bash
diff -u carplay-original.ini carplay-wide.ini
```

Only the three intended lines should change.

### 9.6 Back up the original configuration

Create a backup directly on the head unit:

```bash
hu_ssh 'on -f hu-omap ksh -c "test ! -e /var/opt/conn/carplay/carplay.ini.fullscreen-backup && cp /var/opt/conn/carplay/carplay.ini /var/opt/conn/carplay/carplay.ini.fullscreen-backup"'
```

Keep the local carplay-original.ini file as well.

Do not continue if the backup command fails or a backup already exists. Preserve the existing backup and investigate before retrying. Download the remote backup and compare it with the local original using `cmp`; stop on any mismatch.

### 9.7 Upload the fullscreen configuration

Upload the modified file under a temporary name:

```bash
hu_ssh 'on -f hu-omap ksh -c "cat > /var/opt/conn/carplay/carplay-wide.ini"' < carplay-wide.ini
```

Download the uploaded file for verification:

```bash
hu_ssh 'on -f hu-omap cat /var/opt/conn/carplay/carplay-wide.ini' > carplay-uploaded.ini
```

Compare the files:

```bash
sha256sum carplay-wide.ini carplay-uploaded.ini
```

Both SHA256 hashes must match. Also run `cmp carplay-wide.ini carplay-uploaded.ini` and stop if it returns a nonzero status.

### 9.8 Activate the fullscreen configuration

Once the uploaded file has been verified, run:

```bash
hu_ssh 'on -f hu-omap cp /var/opt/conn/carplay/carplay-wide.ini /var/opt/conn/carplay/carplay.ini'
```

Verify the active configuration:

```bash
hu_ssh 'on -f hu-omap cat /var/opt/conn/carplay/carplay.ini' > carplay-active-readback.ini &&
cmp carplay-wide.ini carplay-active-readback.ini &&
grep -E '^(Width|Height|PhysicalWidth|VideoURL)=' carplay-active-readback.ini
```

Stop if any command fails or the files differ; restore the verified original before restarting.

The expected result is:

```ini
Width=1280
Height=480
PhysicalWidth=208
VideoURL=screen:/any?winid=1280&nodstviewport=0&dstx=0&dsty=0&dstw=1280&dsth=480
```

### 9.9 Restart iDrive

While parked, hold the volume button for
approximately 30 seconds.

Wait for iDrive to restart and reconnect
your iPhone.

CarPlay should now occupy the entire display
without the white rectangle.

This was the successful fullscreen solution
used in our conversion.

### 9.10 Rollback

If the modification causes problems, restore
the original configuration:

```bash
hu_ssh 'on -f hu-omap cp /var/opt/conn/carplay/carplay.ini.fullscreen-backup /var/opt/conn/carplay/carplay.ini'
```

SSH access may need to be enabled again
after restarting the head unit.

If necessary, restore the previous FDL
configuration or set CARPLAY_FULLSCREEN
to nicht_aktiv.

Restart iDrive.

The original CarPlay configuration should
then be restored.

### 9.11 Technical notes

This procedure modifies the active file:

```text
/var/opt/conn/carplay/carplay.ini
```

It does not modify the factory template:

```text
/opt/conn/data/carplay/carplay.ini
```

It does not require:

- Another firmware flash
- HMI binary patches
- Persistent startup hooks
- A complete CarPlay plugin installation
- Remounting the system partition

Future coding changes or firmware updates may
regenerate the active configuration.

If the white rectangle returns, inspect the
active configuration before repeating the fix.

## Final verification

Confirm that:

- ID6 Light loads correctly.
- The original display works correctly.
- Wireless CarPlay connects.
- CarPlay fills the entire display if fullscreen was selected; otherwise verify split-screen.
- Audio and iDrive controls work.
- CarPlay reconnects after restarting iDrive.

Read the current coding data through E-Sys
and preserve a fresh backup:

```text
CAFD_CARPLAY_CONFIRMED_WORKING.ncd
```

Keep a copy of the working carplay.ini file
if the fullscreen fix was required.

Perform a final vehicle diagnostic scan.

Our tested conversion retained the original
APIX1 display and native wireless CarPlay.

## Conversion complete

You have now completed the ID4 to ID6 Light
conversion with native fullscreen wireless
Apple CarPlay.

## Credits and related research

The fullscreen configuration approach was
informed by research into the following project:

https://github.com/st1ng/nbtevo-carplay-advanced

We did not install the complete CarPlay Advanced
plugin during our successful fullscreen fix.

The project was used as a technical reference
for understanding CarPlay display dimensions
and the active configuration file.

## Further reading

- [Recovery and troubleshooting](06-recovery.md)
- [Optional customisations](07-customisations.md)
