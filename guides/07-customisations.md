# 07 - Optional Customisations

[Back to README](../README.md) |
[Previous: Fullscreen CarPlay](05-carplay-activation.md)

## Introduction

These modifications are optional and are not required
for the ID4 to ID6 Light conversion.

Both were successfully performed on our converted
NBT Evo running NBTevo_N18032I with the original
1280 x 480 APIX1 display.

Complete the main conversion before proceeding.

## 1. Install iDriveDeck

iDriveDeck adds additional vehicle information
and customisation menus to iDrive.

Project repository:

https://github.com/inotbarnacle/ID6_apps_prerelease

### 1.1 Download the installer

Open the project's GitHub releases page:

https://github.com/inotbarnacle/ID6_apps_prerelease/releases

Our tested installer version was v0.8.1 for Windows.

Download and extract the appropriate Windows package.

Check the project's compatibility documentation
before using a newer release.

### 1.2 Enable SSH

1. Connect the ENET cable.
2. Keep the vehicle parked with stable power.
3. Open Bavarian SSH Client.
4. Click Enable SSH.
5. Wait for the head unit to be discovered.

Do not install unrelated packages.

### 1.3 Open the iDriveDeck installer

Launch the extracted Windows installer.

The installer opens a local browser interface.

Use the following settings:

| Setting | Value |
|---|---|
| Head unit | NBT Evo (iDrive 6) |
| Operation | Install full-screen apps |
| Connection | Wired ENET |
| Head unit IP | Auto |
| Firmware | Auto |
| Display | Automatic |

Enter the diagnostic gateway address if required.

### 1.4 Check compatibility

1. Click Check compatibility.
2. Confirm the detected firmware and display.
3. Review the SSH host fingerprint.
4. Confirm that the selected apps are compatible.

Our installer detected:

NBTevo_N18032I (1280 x 480)

The installer reported that the required
frameworks and connectors were available.

### 1.5 Install the apps

Select the desired applications.

The applications installed during our conversion
included:

- BoostDeck
- DeckAppearance
- DPFDeck
- EngineCodes
- LaunchDeck
- ShiftDeck
- SportDeck
- WarmDeck

Click Install and wait for verification.

Our installer reported:

Installed and verified 8 menus.

Record the backup location provided by the installer.

### 1.6 Restart iDrive

While parked, hold the volume button for
approximately 30 seconds.

Open My Vehicle and explore the installed menus.

Some features depend on vehicle equipment,
available diagnostic data and firmware compatibility.

Successful installation does not guarantee that
every application or displayed value is supported.

### 1.7 Uninstall

Use the uninstall operation provided by the
iDriveDeck installer.

Follow the project's official restoration instructions:

https://github.com/inotbarnacle/ID6_apps_prerelease/blob/main/AgentReadMe.md#uninstall

The installer reported eight menus installed and verified; individual runtime functionality was not independently validated. Do not rely on third-party dashboard readings for safety-critical decisions. Verify third-party licence terms and use only authorised access.

## 2. Custom My Vehicle image

The default vehicle illustration in ID6 Light
can be replaced with a customised PNG image.

Our conversion replaced the original silver F31
illustration with an image of the owner's blue F31.

No additional firmware flash is required.

### 2.1 Requirements

- Working ID6 Light interface
- ENET cable
- Authorised SSH access
- WSL Ubuntu
- A suitable PNG image

This procedure modifies a factory HMI asset.

Keep a verified backup before making changes.

### 2.2 Enable SSH

Enable SSH using the procedure described in Guide 05.

Open WSL Ubuntu and create a working directory:

```bash
workdir=$(mktemp -d "$HOME/nbt-custom-image.XXXXXXXX")
cd "$workdir"
```

Set your discovered head unit IP address:

```bash
HU_IP=169.254.199.99
```

Replace this example address with your actual
head unit IP.

Create the SSH helper:

```bash
hu_ssh() {
    ssh -T \
        -o HostKeyAlgorithms=+ssh-rsa \
        -o MACs=+hmac-sha1 \
        "root@$HU_IP" "$@"
}
```

Use your authorised SSH credentials when prompted.

### 2.3 Locate the original image

For our F31 running ID6 Light, the asset was:

```text
/opt/hmi/ID5/data/ro/bmw/id6l/assetDB/Domains/Main/Heroes/hero_myvehicle_F31/id6hero_f31.png
```

Different vehicle models and firmware versions
may use different paths.

Define the asset path:

```bash
ASSET=/fs/sda0/opt/hmi/ID5/data/ro/bmw/id6l/assetDB/Domains/Main/Heroes/hero_myvehicle_F31/id6hero_f31.png
```

### 2.4 Back up the original image

Download the original image:

```bash
(set -C; hu_ssh "on -f hu-omap cat $ASSET" > id6hero_f31_original.png)
```

Inspect the downloaded file:

```bash
file id6hero_f31_original.png
```

Our original image had the following properties:

| Property | Value |
|---|---|
| Format | PNG |
| Width | 378 pixels |
| Height | 243 pixels |
| Colour | RGBA |
| Bit depth | 8 bits per channel |
| Interlacing | None |

Open the downloaded image and confirm that it
is the correct original vehicle illustration.

Keep this backup permanently in a separate private location. Stop if download failed, the file is empty or the image is invalid. Record its SHA256 hash.

### 2.5 Prepare your custom image

Take a suitable photograph of your vehicle.

Use an image editor or image generation tool
to prepare a replacement matching the original
vehicle illustration.

Recommended properties for our F31 asset:

- 378 x 243 pixels
- PNG format
- RGBA colour
- Transparent background
- Similar vehicle position and proportions

Save the replacement as:

```text
id6hero_f31_custom.png
```

Place it in your WSL working directory.

Verify the image before uploading:

```bash
file id6hero_f31_custom.png
```

Use only images you have rights to use. Fully decode the PNG in an image editor and confirm 378 x 243, RGBA, 8-bit and non-interlaced; `file` alone does not validate all image data. If access or remounting is not authorised, stop.

### 2.6 Remount the HMI partition

The factory image is stored on a read-only
system partition.

On our tested head unit, the following command
temporarily enabled writing to that partition:

```bash
hu_ssh 'mount -uw qnx6 /net/hu-omap/fs/sda0'
```

Do not continue if this command fails.

Do not modify unrelated system files.

If any step fails after remounting, stop normal execution. If the file was changed, attempt restoration from the verified original, then attempt the read-only remount in section 2.8 even if restoration fails. If the connection or remount fails, seek qualified assistance; do not assume read-only protection has been restored or restart into an unverified state.

### 2.7 Upload the replacement image

Upload the custom PNG directly to the asset path:

```bash
hu_ssh "on -f hu-omap ksh -c 'cat > $ASSET'" < id6hero_f31_custom.png
```

Download the installed image for verification:

```bash
hu_ssh "on -f hu-omap cat $ASSET" > final_readback.png
```

Compare the SHA256 hashes:

```bash
sha256sum id6hero_f31_custom.png final_readback.png
```

Both hashes must match.

If verification fails, restore the original
image before restarting the head unit.

### 2.8 Restore read-only protection

Run:

```bash
hu_ssh 'mount -ur qnx6 /net/hu-omap/fs/sda0'
```

Confirm that the command completes successfully.

### 2.9 Restart iDrive

While parked, hold the volume button for
approximately 30 seconds.

Wait for the interface to load.

The My Vehicle tile should now display
your customised vehicle image.

### 2.10 Restore the original image

If you want to return to the factory image,
enable SSH again and run:

```bash
hu_ssh 'mount -uw qnx6 /net/hu-omap/fs/sda0'
```

Restore the original PNG:

```bash
hu_ssh "on -f hu-omap ksh -c 'cat > $ASSET'" < id6hero_f31_original.png
```

Verify the restored file:

```bash
hu_ssh "on -f hu-omap cat $ASSET" > restored_readback.png
sha256sum id6hero_f31_original.png restored_readback.png
```

Confirm that both hashes match. Even if verification fails, attempt the read-only remount below and seek assistance; do not restart with an unverified asset.

Restore read-only protection:

```bash
hu_ssh 'mount -ur qnx6 /net/hu-omap/fs/sda0'
```

Restart iDrive.

## 3. Technical notes

Our successful image replacement did not require:

- USB installation scripts
- Persistent startup hooks
- HMI binary patches
- Additional firmware flashing
- Temporary filesystem overlays

Firmware updates may overwrite the custom image.

The documented asset path is specific to our
tested F31 and firmware configuration.

## Credits

Thanks to the iDriveDeck developers and the
BMW enthusiast community for their research
and development.

iDriveDeck:

https://github.com/inotbarnacle/ID6_apps_prerelease

## Return to the main guide

[Back to README](../README.md)
