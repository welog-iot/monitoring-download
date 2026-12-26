# Welog Monitoring – downloads

Public download page and releases of **Welog Monitoring**, the Windows and
Linux app by Welog S.R.L. that computes the deflection of a bridge span from inclinometer
readings. The app is free and needs no account.

**[Download the latest version for Windows](https://github.com/welog-iot/monitoring-download/releases/latest/download/Welog-Monitoring-Setup.exe)**
· [Download page, also for Linux](https://welog-iot.github.io/monitoring-download/)
· [All releases](https://github.com/welog-iot/monitoring-download/releases)

The app is proprietary software, distributed free of charge under its
[license agreement](eula/license_it.txt) ([English translation](eula/license_en.txt)).
This repository contains no source code.

## For maintainers

- **Releases** are created automatically by the private source repository's
  release workflow when a version tag is pushed there. Don't edit or delete
  release assets by hand: installed apps read `latest.yml` (Windows) and
  `latest-linux.yml` (Linux) to update themselves, and the download buttons link
  to `Welog-Monitoring-Setup.exe` and `Welog-Monitoring.AppImage` of the latest
  release. The page hides the Linux parts if that release has no AppImage.
- **The page** is `index.html`, served by GitHub Pages from the `main` branch.
  It has no build step, no cookies and no analytics.
- **The license texts** in `eula/` are copies of `desktop/build/license_*.txt`
  in the source repository, which the installer shows. Change both together.
- **Code signing:** once releases are signed, remove the "Windows protected your
  PC" installation step from `index.html`.
- **Never commit source code, build tooling or secrets here**: this repository
  is public.
