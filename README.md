<p align="center">
  Tusm Launcher is a custom launcher for Minecraft that allows you to easily manage multiple installations of Minecraft at once.<br />
  <br />This project is based on open-source launcher software and includes the required upstream license notices.
</p>

## Installation

- Releases and build instructions for Tusm Launcher are available in the [GitHub repository](https://github.com/tusmocraft/tusmlauncher).
- Build status can be found in the [GitHub Actions](https://github.com/tusmocraft/tusmlauncher/actions) tab.

### Development Builds

Please understand that these builds are not intended for most users. There may be bugs, and other instabilities. You have been warned.

There are development builds available through:

- [GitHub Actions](https://github.com/tusmocraft/tusmlauncher/actions)
- [GitHub Releases](https://github.com/tusmocraft/tusmlauncher/releases)

These have debug information in the binaries, so their file sizes are relatively larger.

Prebuilt Development builds are provided for **Linux**, **Windows** and **macOS**.

On Linux, package and installation formats are published through the Tusm Launcher repository.

## Community & Support

Create a GitHub issue if you find a bug or want to suggest a new feature:

https://github.com/tusmocraft/tusmlauncher/issues

## Translations

Translation contributions can be proposed through the Tusm Launcher repository.

## Offline mode

Tusm Launcher supports local offline accounts without connecting a Microsoft account. Offline accounts can be used for local/offline play and do not verify ownership of Minecraft. Access to the full online game requires a Microsoft account that owns Minecraft.

## Building

To build Tusm Launcher on Fedora, install the Qt6, Java, CMake and development packages listed in the project documentation, then run:

```bash
cmake -S . -B build-fedora -G Ninja \
  -DCMAKE_MAKE_PROGRAM=/usr/bin/ninja \
  -DLauncher_MSA_CLIENT_ID="YOUR_MICROSOFT_CLIENT_ID"
cmake --build build-fedora -j"$(nproc)"
```

## Redistribution and Custom Builds

You are free to fork, redistribute and provide custom builds as long as you follow the terms of the [license](LICENSE) (this is a legal responsibility), and if you made code changes rather than just packaging a custom build, please do the following as a basic courtesy:

- Make it clear that your build is Tusm Launcher and is not endorsed by unrelated projects.
- Use your own API keys in [CMakeLists.txt](CMakeLists.txt), or set optional keys to empty strings (`""`) to disable those integrations.

If you have any questions or want any clarification on the above conditions please make an issue and ask us.

If you are building Tusm Launcher for a distribution, set `Launcher_BUILD_PLATFORM` to a slug representing that distribution.

Note that if you build this software without removing the provided API keys in [CMakeLists.txt](CMakeLists.txt) you are accepting the following terms and conditions:

- [Microsoft Identity Platform Terms of Use](https://docs.microsoft.com/en-us/legal/microsoft-identity-platform/terms-of-use)
- [CurseForge 3rd Party API Terms and Conditions](https://support.curseforge.com/en/support/solutions/articles/9000207405-curse-forge-3rd-party-api-terms-and-conditions)

If you do not agree with these terms and conditions, then remove the associated API keys from the [CMakeLists.txt](CMakeLists.txt) file by setting them to an empty string (`""`).

## License

All launcher code is available under the GPL-3.0-only license.

The logo and related assets are under the CC BY-SA 4.0 license.
