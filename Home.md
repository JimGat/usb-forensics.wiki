# usb-forensics

![PinZero Labs P-trace logo](https://github.com/JimGat/usb-forensics/blob/main/docs/assets/pinzero-p-trace-logo.png)

**A PinZero Labs project** · [pinzerolabs.com](https://pinzerolabs.com)

Toolkit and SOP for safely analyzing **unknown / suspect USB devices** on a sacrificial
Linux analysis host (Debian-family primary; Fedora, Arch and openSUSE also supported, see
[Dependencies](Dependencies)):

- **Identify** what a device really is (descriptors, interfaces, IDs) *without*
  letting any driver bind to it.
- **Detect** BadUSB behaviour: keystroke injection, hidden hubs / piggy-backed
  microcontrollers, network-adapter implants, O.MG-style cables, delayed
  **mode switching / re-enumeration**.
- **Capture** all USB traffic (usbmon) and analyze it: enumeration timeline,
  identity changes, SCSI commands (eject/vendor), decoded injected keystrokes,
  LED-based fingerprinting/exfiltration.
- **Image** storage once, read-only, with hash verification and a second-read
  consistency check. After that, **never plug the device in again**.
- **Analyze the image** offline: deleted files, macros (VBA source recovered),
  remote-template/DDE/OLE tricks, PDF JavaScript, LNK/autorun/desktop.ini
  traps, scripts and encoded PowerShell, executables, **NTFS alternate data
  streams** (hidden payloads, Mark-of-the-Web provenance), ClamAV/YARA, and a
  **defanged list of every URL/domain** (`evil[.]com`) found in files, archives,
  documents and unallocated space.

 the full procedure (hardware setup, RF/WiFi survey, O.MG cable
> checks, imaging, Known Clean hand-back, payload detonation in a VM) is in the
> **[project wiki](https://github.com/JimGat/usb-forensics/wiki/Standard-Operating-Procedure)**
> (also in the repo: [docs/SOP.md](Standard-Operating-Procedure)).

**Read the procedure first: [[Standard Operating Procedure|Standard-Operating-Procedure]]**

## Install

```bash
git clone https://github.com/JimGat/usb-forensics usb-forensics && sudo bash usb-forensics/install.sh
```

or straight from GitHub (pin a release tag you have reviewed; piping a script into a
root shell trusts whoever controls that URL):

```bash
curl -fsSL https://raw.githubusercontent.com/JimGat/usb-forensics/v1.0.0/install.sh | sudo bash -s -- --ref v1.0.0
```

The installer installs dependencies with the system package manager (apt, dnf, pacman
or zypper; the list is in [docs/DEPENDENCIES.md](Dependencies)), deploys to `/opt/usb-forensics`, adds
`usbf-*` commands to `/usr/local/bin`, reports whether the running kernel is
vulnerable to known USB-reachable bugs, and runs the offline self-test.
After installing packages it **verifies** every dependency and host capability
(`bin/check_deps.sh`, also installed as `usbf-doctor`) and stops if anything
required is missing. Missing *recommended* tools (ClamAV, YARA, bulk_extractor,
7z, oletools, mtools) are listed as reduced coverage, and `analyze_image.py`
prints any skipped scanner under "Coverage gaps" in its report.
Options: `--no-deps --no-test --no-host-checks --force --lockdown --prefix --bindir --ref --uninstall [--purge]`.

The installer is built to fail safe and can be re-run at any time (upgrade = run it again):

- **Works however it's started:** via `sh` or `bash`, with or without the executable
  bit, from a checkout or piped from curl.
- **Logs every run** to `/var/log/usb-forensics/`.
- **Package managers:** apt waits for the dpkg lock and repairs an interrupted dpkg run;
  pacman waits for its lock and does a full sync+upgrade, as Arch requires. Index
  refreshes and failed packages are retried, and alternatives are tried in order
  (e.g. `7zip`, then `p7zip`).
- **Validates before deploying:** files are staged and checked (shell/Python syntax,
  JSON, required files) and a `MANIFEST.sha256` is written. Only then is the new
  version swapped in atomically, so a failed upgrade leaves the previous install
  working.
- **Never touches evidence:** `cases/` is moved across, never copied or deleted.
- **Fixed permissions and PATH:** modes and ownership are set no matter what the
  checkout had. Wrappers set their own PATH, and commands are linked where `sudo`
  can find them if its `secure_path` lacks `/usr/local/bin`.
- **Refuses to do damage:** a system directory as `--prefix`, a prefix inside the
  source, overwriting files it didn't create, or `--uninstall` on a directory that
  isn't a usb-forensics install.
- **Self-test as you:** runs as the invoking (non-root) user.
- **Behind a proxy**, use `sudo -E bash usb-forensics/install.sh` so the proxy
  settings survive sudo.

## Quick start

```bash
sudo usbf-lockdown enable                      # quarantine new USB devices
lsusb -t                                       # pick an empty bus for the suspect
sudo usbf-triage --case CASE-001 --claimed storage --bus 3 --image --watch 900
# plug in when prompted ... unplug when told

usbf-image /opt/usb-forensics/cases/CASE-001/evidence/CASE-001_3-4_lun0.dd
cat /opt/usb-forensics/cases/CASE-001/evidence/*_analysis/domains_of_interest.txt
usbf-selftest                                  # offline self-test (no hardware)
usbf-doctor                                    # dependency / host readiness check
```

## Links

- [[Standard Operating Procedure|Standard-Operating-Procedure]]: full step-by-step procedure
- [[Dependencies|Dependencies]]: every package, why it's needed, per distribution (apt, dnf, pacman, zypper)
- [Source code and README](https://github.com/JimGat/usb-forensics)
- [Releases](https://github.com/JimGat/usb-forensics/releases) / [Issues](https://github.com/JimGat/usb-forensics/issues)
- [License: Apache-2.0](https://github.com/JimGat/usb-forensics/blob/main/LICENSE)
