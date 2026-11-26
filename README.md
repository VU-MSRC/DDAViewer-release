# DDA Viewer — downloads

**[⬇ Download the latest release](../../releases/latest)**

DDA Viewer is a desktop application from the Vanderbilt Mass Spectrometry
Research Center for viewing, searching and analysing data-dependent-acquisition
(DDA) proteomics experiments from Bruker `.d` and Thermo `.raw` files: SAGE and
Comet searches with mokapot FDR, protein grouping, coverage maps, annotated
MS/MS spectra, MS1 label-free quant, MSstats, and reports for
MaxQuant/MSFragger/Skyline workflows. This repository holds the installers
and the example data; it exists so the downloads are public while the source
stays in the lab's private repository.

## What to download

| File | Platform | What it is | Do you need it? |
|---|---|---|---|
| `DDAViewer-Setup-<version>.exe` | Windows 10/11, 64-bit | The full application. Python, Qt, the Thermo reader and both search engines (SAGE and Comet) are bundled — **no prerequisites**, and your own Python or R installations are not touched. | Yes, on Windows |
| `DDAViewer-MSstats-Payload-<version>.exe` | Windows | A private copy of R with MSstats, for running new differential-abundance analyses inside the application. R is GPL-licensed, so it ships as a separate optional download. | Only if you want to *run* MSstats. Results already stored in a `.ddaa` file display without it. |
| `DDAViewer-<version>-linux-x86_64.tar.gz` | Linux x86_64 (glibc ≥ 2.35: Ubuntu 22.04+, Debian 12+, Fedora 36+, RHEL/Rocky 9+) | The same full application. Unpack and run `./install.sh` — per-user, no root; `./install.sh --uninstall` removes it. SAGE, Comet and the Thermo reader are bundled; Thermo `.raw` additionally needs your distribution's `mono`; MSstats uses your own R with the MSstats package. | Yes, on Linux |
| `DDAViewer-Reader-<version>-macos-arm64.dmg` | macOS 12+, Apple silicon | **Viewer only**: opens any `.ddaa` and shows everything in it, including stored MSstats results; runs no searches. Unsigned — first launch: right-click the app → Open → Open. No Intel build. | For reading results on a Mac |
| `SHA256SUMS-*.txt` | all | Checksums of the files above. | To verify a download (see below). |
| `latest.json` | — | Machine-readable description of the release. | Used by automated update checks; not for people. |

On Windows, install the application first, then the MSstats payload if you want
it — the payload finds the application through its uninstall entry and installs
beside it. To upgrade, run the new `DDAViewer-Setup` over the existing
installation; settings and files are kept.

## Example data

Ready-to-open results files (`.ddaa`) for trying the viewer without running a
search — **[Example data →](../../releases/tag/example-data)**

* **BSA standard, Thermo Orbitrap Exploris** (11 MB) — nine injections on two
  instruments, MS1 quant, full MS/MS spectra. Also bundled in every installer:
  *Help → Open example experiment*.
* **K562 with and without DDM, Bruker timsTOF** (199 MB, download-only) — a
  whole-proteome comparison (366k PSMs, 13.9k protein groups) with MS1 quant
  and a stored MSstats run. A compact copy: the spectra are SAGE's matched
  peaks, not the full scans. *Help → More example data online…* opens this
  page from the application.

The instrument files behind them, one zip per run — not needed to open the
examples, only to re-run the searches yourself:

* **[BSA raw files →](../../releases/tag/example-raw-bsa)** — nine Thermo
  `.raw` (~120 MB zipped each)
* **[K562 ± DDM raw files →](../../releases/tag/example-raw-ddm)** — six Bruker
  `.d` folders (0.7–0.85 GB zipped each). A ProteomeXchange accession will be
  added here when available.

## Windows SmartScreen

The installer is not code-signed, so the first time you run it Windows shows
**"Windows protected your PC"**. Click **More info**, then **Run anyway**. If
you would rather check the file before trusting it, compare its checksum with
the published one:

```powershell
Get-FileHash .\DDAViewer-Setup-<version>.exe -Algorithm SHA256
Get-Content .\SHA256SUMS-full.txt
```

The two hex strings must match. (`sha256sum -c SHA256SUMS-linux.txt` and
`shasum -a 256 -c SHA256SUMS-macos-arm64.txt` do the same on Linux and macOS.)

## Requirements

Windows 10 or 11 (64-bit), or a Linux distribution listed above, or macOS 12+
on Apple silicon for the viewer. About 700 MB of disk for the full application
and a further 500 MB for the Windows MSstats payload. Reading Thermo `.raw`
files uses the .NET Framework already built into Windows (on Linux, `mono`).
A whole-proteome search wants 16 GB of RAM or more; the viewer needs far less.

## Licences

DDA Viewer itself is MIT-licensed. The Windows and Linux builds include the
Thermo Fisher Scientific RawFileReader libraries under the RawFileReader
Software Licence Agreement of Thermo Finnigan LLC: you may use them within
this application on computers you control, but you may **not** extract,
repackage or redistribute them — direct colleagues here rather than sending
them a copy. The full terms are shown by the installer and in the
application's About box. The macOS viewer contains no Thermo components.
Third-party Python components are listed with their licences in
`THIRD-PARTY-NOTICES.md`, installed alongside the application.

## Problems

Use *Help → Report a problem…* in the application (it fills in the versions
and the file shape and shows you the text first), or open an issue in this
repository with the version (shown in the About box), your operating system,
and what you were doing. Do not attach raw data files to issues.
