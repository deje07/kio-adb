# KIO ADB

Browse and transfer files on connected Android devices from Dolphin and other KDE applications. The worker uses the Android shell user's filesystem permissions.

## Features

- Browse directories and inspect file metadata, including size, permissions, and modification time.
- Download files and upload directly to the device with overwrite support.
- Create directories, rename or move files and directories, and permanently delete files and empty directories.

## Binaries

For Ubuntu 26.04 (and later) it can be downloaded from the [GitHub latest release page](https://github.com/deje07/kio-adb/releases/latest).

## Build

### Ubuntu 26.04 LTS

```sh
sudo apt install build-essential cmake extra-cmake-modules qt6-base-dev libkf6kio-dev adb
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_EXPORT_COMPILE_COMMANDS=1
cmake --build build --parallel
sudo cmake --install build
```

Restart Dolphin after installing the worker.

### Arch-based distributions

From the repository root, use the included [PKGBUILD](arch/PKGBUILD)
to build and install the tagged release. Run `makepkg` as your regular user.

```sh
sudo pacman -Syu --needed base-devel
cd arch
makepkg --syncdeps --check --install
```

`makepkg` installs missing dependencies through `pacman` and runs the mock-ADB
tests without an Android device or emulator. Restart Dolphin after installation.

The package recipe lists x86_64 and ARM64 (`aarch64`). The ARM64 build has
yet to be tested.

## Connect and browse

1. Enable USB debugging on the phone, connect it, and approve the debugging prompt.
2. Open **Network → ADB** in Dolphin, or enter `adb:/` in the location bar.
3. Open a device to access its shared storage at `/sdcard/`.

Device URLs include the selected ADB identifier, for example `adb://emulator-5554/sdcard/` or
`adb://192.168.1.20:5555/sdcard/`. Identifiers that would change during URL parsing use an
`id-` host encoding. For an old bookmark such as `adb:/sdcard/`, select the device under
`adb:/` and bookmark the new URL.

Copy files between Dolphin windows to download or upload them. For deletions, use Dolphin's **Delete** action.

Uploads use a local temporary file, then push directly to the requested Android path. An interrupted push can leave a partial destination file. Upload resume is unsupported. The device needs a modern Android shell with Toybox utilities including `stat` and `mv -T`.

## License

LGPL-2.0-or-later. See [LICENSE](LICENSE).
