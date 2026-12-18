# Changelog

All notable changes to Canary are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and Canary uses [Semantic Versioning](https://semver.org/).

## [0.1.17] - 2026-12-18

- Choosing Share data right after an update now sends the first report straight away. Before, if Canary was still on its first scan, it waited 10 minutes and needed the dashboard or tray to stay open.
- The tray icon no longer disappears when Canary updates. It could quit if it checked at the moment the program file was being replaced, and only came back at the next sign-in.

## [0.1.16] - 2026-12-18

- Canary asks once, when the dashboard first opens, whether you'd like to share data to help improve it. It's off unless you choose Share data, and you can see exactly what's shared before you decide. A report is sent once a month and after updates: PC and part models, drive health figures, what Canary found or couldn't read, and where it crashed, with a random ID. It never includes names, serial numbers, files, drive letters or other apps. Change it any time in Settings; turning it off deletes what was shared.
- `canary scan --json` says which step failed when a battery can't be read, and whether the PC is a laptop.

## [0.1.15] - 2026-12-14

- Submitted to winget as BashfulBuck.Canary. Once it is accepted, `winget install BashfulBuck.Canary` installs Canary and `winget upgrade` keeps it current.
- Settings > Apps now shows the version that is actually installed. Before, it kept showing the version first installed after Canary updated itself. The publisher is now listed as Bashful Buck.

## [0.1.14] - 2026-12-12

- Maintenance and repair recommendations, with a button for each:
  - Low free space on a volume (stricter for C:, which Windows needs for updates), with Open storage settings. Drive cards show each volume's free space.
  - A volume that Windows hasn't optimized for over 45 days: TRIM on an SSD, or defragmenting a fragmented hard drive, with Optimize now. Not offered for failing or USB drives.
  - TRIM turned off for the whole PC, with Turn TRIM on.
  - A volume marked to be repaired at the next restart.
  - File system damage that needs an offline repair offers Repair at next restart. When Check for errors finds problems it can't fix while the volume is in use, it sets that repair up.
  - Windows Update failing to install the same update again and again, with Repair Windows files.

## [0.1.13] - 2026-12-12

- A Copy button on each finding copies it ready to share. The text has the level and title, the component (with its model and drive letters), the advice, and the Canary version and PC name. "Copy for sharing" in the right-click menu does the same.

## [0.1.12] - 2026-12-12

- Right-click to copy in the app: a card's name and details, values in Details ("Copy" or "Copy with label"), findings, notes, hardware events, SMART rows or the whole table, alerts, and sidebar entries.
- "Check for updates" in the tray icon's menu. It opens the dashboard, which checks and shows the result, or offers to install.

## [0.1.11] - 2026-12-12

- The System card is now the Windows card. It tracks how long the PC takes to start (the firmware stage, then Windows up to the sign-in screen), to sign in, for startup apps to settle, to shut down and to restart, with history charts. It gives advice when:
  - startup is slow, or has slowed down since earlier months, with what held it up, such as devices and drivers;
  - the firmware (BIOS) stage is slow;
  - startup apps keep the PC busy after sign-in, naming the slowest, with a button that opens Settings > Apps > Startup;
  - a shutdown or restart didn't finish, or shutdowns are slow;
  - updates are waiting for a restart.
  Startup measurements need the background service.
- Firmware and driver checks, once a day in the service:
  - **CPU:** the microcode it runs, compared with the newest Intel has published.
  - **13th and 14th gen Intel CPUs:** without the 0x12B fix, a warning to update the BIOS.
  - **Drives:** known bad firmware (Samsung 980 PRO and 990 PRO, Crucial MX500) is flagged.
  - **Windows Update offers:** firmware for the PC or a drive, and graphics drivers newer than the one installed, get a button that opens Optional updates.
  - **Graphics driver:** flagged when it is over a year old.
- A shutdown that hung and was turned off is no longer counted as a sudden power loss on the Motherboard card.

## [0.1.10] - 2026-12-12

- A Motherboard card, with the board's model and BIOS version and date. It warns when the CMOS battery needs replacing: the clock had lost its time at startup (flat) or Windows keeps putting it forward by minutes (getting weak). It also shows sudden power losses (no blue screen, no power button: usually the power supply) and corrected PCIe errors.
- Findings can now offer a test or repair, with a button and its progress and result:
  - **Drives:** "Start the drive's self-test" (the drive's own extended test, for SATA and most USB drives) when there are signs that could be the drive or its connection. The last self-test result is shown, and a failed one is Critical. "Check D: for errors" (`chkdsk /scan`) when Windows reports file system damage, unless the drive itself is failing: then it says to copy files off first.
  - **Windows:** "Repair Windows files" (DISM, then SFC) after repeated crashes or damage on C:.
  - **Memory:** the memory test button, as before.
  - **CPU and GPU:** what to do: a stability test with BIOS defaults, or a clean driver reinstall.
- New warning signs: file system damage now shows on the drive it's on, drives that disconnect unexpectedly, blue screens that point to the CPU (CLOCK_WATCHDOG_TIMEOUT) or the graphics driver (VIDEO_TDR_FAILURE and others), the firmware holding the CPU back, and a GPU fan that has stopped while the card is hot. 13th and 14th gen Intel CPUs with signs of instability get advice about the BIOS fix.
- Blue screens are no longer also counted as unexpected shutdowns. Freezes that needed the power button are shown on their own.

## [0.1.9] - 2026-12-12

- Canary now looks for the signs of failing RAM that show up on PCs without ECC memory: blue screens with stop codes that bad RAM causes (MEMORY_MANAGEMENT, PAGE_FAULT_IN_NONPAGED_AREA and others), and different programs crashing with access violations or heap corruption. Until now it only counted ECC-corrected errors, which most PCs can't report.
- When those signs add up, Memory shows "Run a memory test" with a button that opens Windows Memory Diagnostic. A test that passes clears it; crashes after a passed test suggest a longer test with MemTest86.
- Blue screens show the stop code's name, and the event lists keep the newest events of each kind, so a flood of one (a failing drive's bad blocks) no longer hides the rest.

## [0.1.8] - 2026-12-11

- After installing an update, the service is back within seconds. Windows waited up to 10 minutes to restart it when there had been several updates in a day. (This takes effect for updates after this version.)

## [0.1.7] - 2026-12-11

- A light theme. Settings > Appearance picks Auto (follows Windows), Light or Dark; the choice is per user and applies straight away.

- The background service uses about 9 MB of memory instead of 30. NVIDIA's monitoring library, which takes 20 MB that the driver never gives back, now runs in a helper process that closes 30 seconds after its last use.

- A Settings page in the dashboard: Windows notifications and the alert level, ntfy and webhook alerts with a "Send test alert" button, the web dashboard (on or off, this PC or the network, port, its links), other PCs, automatic updates and the CPU temperature driver. The service uses saved settings straight away, so the web dashboard starts and stops without a restart. Only administrators can change settings.

## [0.1.6] - 2026-12-11

- CPU temperature, on Intel CPUs and AMD Ryzen and newer, with a Watch at 90°C and a Warning at 98°C. It's read through the PawnIO driver, which installing the service now installs if it's missing (and uninstalling removes, if Canary installed it). Set `monitor.cpu_temp_driver` to `false` to leave the driver alone. `canary licenses` shows the license of the PawnIO modules Canary includes.
- `canary service install` starts the tray icon straight away, instead of at the next sign-in.

## [0.1.5] - 2026-12-11

- Alerts can go to your phone or a chat channel: set an ntfy topic (`canary config set alerts.ntfy_url https://ntfy.sh/<topic>`) or a webhook URL (`alerts.webhook_url`; Slack and Discord URLs work as they are). `canary notify test` sends a test alert to every channel.
- The web dashboard can show several PCs: list the other PCs' dashboard addresses in `web.peers`, and a bar at the top shows each PC with its score. Click one to see its components and alerts. When the dashboard listens on the network (`web.bind`), Canary allows it through Windows Firewall on private and domain networks.
- A drive whose error count keeps growing reminds you at most once a day, instead of notifying again on every scan.

## [0.1.4] - 2026-12-09

- Once the background service is installed, click "Background service" in the dashboard's status bar to see whether it's running and to restart or uninstall it. If the service is stopped, the banner at the top offers to start it again.

## [0.1.3] - 2026-12-09

- A graphics card that Windows lists more than once (seen with one GTX 1050 listed four times) shows up once. Cards are now told apart by the PCI slot they're in, so two identical cards still show as two.

## [0.1.2] - 2026-12-09

- The dashboard tells you when an update is available and shows what changed in each new release. Click Update to install it; Canary restarts on the new version.

## [0.1.1] - 2026-12-08

- Drive pages show the drive's volume letters, e.g. "SSD · 512 GB · USB (G:)".

## [0.1.0] - 2026-12-08

First release.

- Health score (0â€“100) for every component: system, CPU, memory, graphics
  cards, drives and batteries, plus an overall score.
- Drive health from NVMe health logs and SATA SMART data, including
  reallocated, pending and uncorrectable sectors, wear, temperature and
  drives that take seconds to answer. Sleeping drives are not woken.
- Hardware problems Windows has logged: bad blocks, I/O retries, file system
  corruption, hardware errors (WHEA), unexpected shutdowns, blue screens and
  graphics driver resets.
- `canary scan` prints a report in the terminal (`--json` for scripts, exit
  code by health level).
- Desktop dashboard with history charts, alerts and hardware events.
- Background service (`canary service install`) for continuous monitoring,
  with a tray icon and Windows notifications when a problem appears or gets
  worse.
- Optional web dashboard (`canary config set web.enabled true`).
- Signed automatic updates from this repository.
