# Shawty

Run SBB Mobile in a persistent, headless Android VM on an x86-64 Linux host. Shawty uses Google's Android Emulator with KVM, a Pixel 6 profile, and an Android 15 Google Play image. A systemd user service keeps the guest running, and scrcpy gives you a screen over SSH. [Android Virtual Devices](https://developer.android.com/studio/run/managing-avds) · [SBB Mobile](https://play.google.com/store/apps/details?id=ch.sbb.mobile.android.b2c)

## Host setup

Use an x86-64 Linux host with systemd and working KVM. Have at least 4 virtual CPU threads, 8 GB host RAM and about 15 GB free disk space for the SDK, guest and first install. The emulator gets 4 GB RAM. If the Linux host is itself a VM, the hypervisor must expose nested virtualization and `/dev/kvm`. [Android Emulator acceleration](https://developer.android.com/studio/run/emulator-acceleration)

Install Java 21, Git, curl, unzip and the emulator's Linux libraries. On Fedora, for example:

```sh
sudo dnf install java-21-openjdk-headless git curl unzip mesa-libGL mesa-libEGL \
  libX11 libXcomposite libXcursor libXdamage libXi libXrandr libXtst libxcb \
  libxkbcommon-x11 alsa-lib pulseaudio-libs nss fontconfig
```

If `/dev/kvm` is owned by the `kvm` group and you lack access, add your VM user to that group and log in again. Enable lingering to keep the user service running after logout and to start it at host boot.

```sh
sudo usermod -aG kvm "$USER"   # only if the user needs KVM group access
sudo loginctl enable-linger "$USER"
```

## Provision and install SBB Mobile

Run as the VM user on the Linux host.

```sh
git clone https://github.com/eisenmond/shawty.git
cd shawty
./shawty setup
```

Setup downloads and verifies the pinned SDK command-line tools, installs the Emulator, ADB and Google Play image, creates the AVD, and starts both user services. The SDK tools prompt for the applicable [Google SDK terms](https://developer.android.com/studio#terms-and-conditions). Once Android is ready, the script opens SBB Mobile in Google Play. Connect with scrcpy, sign in to Google Play, and tap **Install**. Run `./shawty status` on the host to verify that the app is installed.

If you have a trusted, signed SBB Mobile APK or a complete set of compatible split APKs, you can install it during provisioning. Use `--accept-sdk-licenses` only after agreeing to the SDK terms.

```sh
./shawty setup --accept-sdk-licenses /path/to/sbb.apk

# Or install on a running VM using a complete set of split APKs.
./shawty install /path/to/base.apk /path/to/split_config.x86_64.apk /path/to/other-required-split.apk
```

ADB installs the supplied files and verifies the Android package ID. The Play Store chooses the appropriate build automatically. Availability depends on what Google Play offers for the account and virtual device. Verify the SBB features you need on the actual VM.

## Connect to the screen

Install scrcpy and Android Platform Tools on your workstation. Use an ADB client with the same protocol version as the host. Keep the SSH tunnel open in one terminal, then run scrcpy in another. [scrcpy SSH tunnel guide](https://github.com/Genymobile/scrcpy/blob/master/doc/tunnels.md#ssh-tunnel)

```sh
ssh -NT -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:15038:127.0.0.1:5038 \
  -L 127.0.0.1:27183:127.0.0.1:27183 user@vm-host
```

```sh
ADB_SERVER_SOCKET=tcp:127.0.0.1:15038 \
  scrcpy --serial=emulator-5580 --force-adb-forward --port=27183
```

The ADB and emulator ports are for loopback access. Use a host with trusted local users and keep ports `5038` and `5580`–`5581` private. The ADB tunnel gives access to the Android guest.

## Operate the VM

```sh
./shawty status
./shawty store
systemctl --user stop shawty.service
systemctl --user start shawty.service
journalctl --user -u shawty.service -u shawty-adb.service -f
```

The SDK and guest data live under `~/.local/share/shawty`. Rerunning `./shawty setup` reuses the AVD and retains the installed apps and Google sign-in. If the first boot needs more than five minutes, set `SHAWTY_BOOT_TIMEOUT` in seconds when invoking setup.
