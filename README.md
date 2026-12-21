<div align="center">

# NS Code by NYXARA INDIA

**A fast, lightweight code editor for a focused modern workflow.**

[![Latest release](https://img.shields.io/github/v/release/nyxaraindia/ns-code-releases?label=latest%20release)](https://github.com/nyxaraindia/ns-code-releases/releases)
[![Windows](https://img.shields.io/badge/platform-Windows%207%20or%20later-0078D6?logo=windows&logoColor=white)](#system-requirements)
[![GitHub downloads](https://img.shields.io/github/downloads/nyxaraindia/ns-code-releases/total?label=downloads)](https://github.com/nyxaraindia/ns-code-releases/releases)

[**Download for Windows (.exe)**](https://github.com/nyxaraindia/ns-code-releases/releases)

</div>

NS Code is an independently developed, Rust-powered desktop code editor from **NYXARA INDIA**. It is designed to launch quickly, stay lightweight on memory, and keep everyday development work in a clean, modern environment.

This repository hosts official Windows binary releases, release documentation, and issue tracking. It does not contain NS Code's proprietary source code.

## Key Features

- **Fast and lightweight:** Rust-powered desktop performance for a responsive editing experience.
- **Low memory footprint:** Designed to use system resources efficiently while you work.
- **Modern interface:** A clean workspace built to keep attention on your code.
- **Extensions and workflow:** Flexible extension support and a workflow designed to adapt to the way you build.

## System Requirements

The following are baseline estimates for running the Windows desktop application. Check the notes for a specific release for any updated requirements.

| Component | Baseline |
| --- | --- |
| OS | Windows 7 or later |
| Processor | 64-bit dual-core processor or better |
| RAM | 2 GB minimum; 4 GB recommended for typical projects; 8 GB or more recommended for large projects |
| Storage | 150 MB free space for installation; additional space for project files and working data |

For a large project with around 200 GB of stored files, plan for at least 200 GB of available storage in addition to the installation space, and 8 GB or more of RAM. Actual memory use depends on project activity, extensions, and build tools; leave extra storage for generated files and backups.

## Quick Installation & Verification

1. Open the [Releases page](https://github.com/nyxaraindia/ns-code-releases/releases) and download the latest Windows `.exe` installer.
2. Before running it, compare its SHA-256 hash with the checksum published for that release. In PowerShell, replace the filename with the installer you downloaded:

   ```powershell
   Get-FileHash .\NS-Code-Setup.exe -Algorithm SHA256
   ```

3. Install the application by opening the downloaded `.exe` and following its prompts.

Only download installers from this repository's GitHub Releases. See [SECURITY.md](SECURITY.md) for checksum verification details and vulnerability reporting.

## Screenshots / Preview

Preview images will be added here when official screenshots are available.

## Support, Bug Reports & Credits

- **Bug reports:** [Open a bug report](https://github.com/nyxaraindia/ns-code-releases/issues/new?template=bug_report.md) with your Windows version, NS Code version, and reproducible steps.
- **Feature requests and questions:** [Open an issue](https://github.com/nyxaraindia/ns-code-releases/issues).
- **Security concerns:** Follow the private reporting guidance in [SECURITY.md](SECURITY.md).

Created and maintained independently by **NYXARA INDIA**.
