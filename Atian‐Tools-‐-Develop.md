This page explains how to develop for atian-tools

## Dependencies 

Few dependencies are required.

- [Visual Studio](https://visualstudio.microsoft.com/) 2022 or Visual Studio 2026 with MSVC v143 build tools
- [cmake](https://cmake.org/)
- [PowerShell](https://github.com/PowerShell/PowerShell) or Windows PowerShell
- [vcpkg](https://vcpkg.io/)
- [qt](https://www.qt.io/) (UI development)
- Java (GSC Grammar development)

## Create solution

Using PowerShell, call the `scripts/setup.ps1` script, it will create the solution for visual studio in the `build` directory.

## Release

### Custom Release

To release a custom built package, after a compilation the `scripts/package.ps1` script can be used to create an acts package.

### Deploy Release

When pushing code to a repository with Github Actions, the repository will be automatically compiled and available in the `Releases`. The `latest_build` tag contains the latest build.

To release a new version, call the scripts/setversion.ps1` script with the wanted version.

```pwsh
scripts/setversion.ps1 3.2.1
```

It'll update the version file, the file `release/RELEASE.MD` contains the release note.

The action `actions/workflows/build.yml` can be triggered with a release build.

## Contribute to the repository

See [CONTRIBUTING.md](https://github.com/ate47/atian-cod-tools/blob/main/.github/CONTRIBUTING.md) to add feature.