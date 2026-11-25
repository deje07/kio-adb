# kio-adb

KDE Frameworks 6 KIO worker for Android devices over ADB. Worker and protocol metadata are in `src/`, integration tests in `tests/`, and Debian packaging in `deb/`.

## Build and test

For routine validation, build and run the mock-ADB integration suite. It requires no Android device.

```sh
cmake -S . -B build -DKIO_ADB_EMULATOR_TEST=ON -DCMAKE_EXPORT_COMPILE_COMMANDS=1
cmake --build build --parallel
ctest --test-dir build --output-on-failure -E '^adb-emulator-'
```

For emulator tests, install Android Emulator and Platform-Tools in the SDK and explicitly select a disposable Android Virtual Device (AVD). Each test boots headlessly with `-wipe-data`, erases the AVD's user data, and shuts down the emulator on exit.

```sh
ANDROID_SDK=/path/to/sdk KIO_ADB_TEST_AVD=test-avd \
    ctest --test-dir build --output-on-failure -R '^adb-emulator-'
```

If console port 5580 is occupied, set `KIO_ADB_TEST_PORT` to a free even port from 5554 to 5682 with the next port also free for ADB.

For a manual smoke test in Dolphin, open a device under `adb:/` and create a folder under `Download/`. Upload a nonempty file and a zero-byte file, download both to a different local folder, and compare them with the originals. Repeat an upload to check the overwrite prompt, then rename and delete both remote files and remove the empty folder.

## Worker changes

- Test behavior through KIO jobs and add mock-ADB cases where they can reproduce it.
- For transfers, test the affected direction and verify contents plus progress or errors.
- For path handling, cover filenames with spaces or quotes, reuse the remote-shell quoting helper, and preserve device selection via `adb://` URLs.
- Minimize external dependencies. Ask before adding one and document it in the packaging files.

## GitHub workflow

- When starting a fix, assign the issue to the user and link it to a new git-flow branch.
- Add tests as needed, run the full suite, commit automatically if it passes, and open a pull request.
- Include only changes in release notes.
