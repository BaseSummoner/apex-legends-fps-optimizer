<div align="center">

# Apex Legends FPS Optimizer

**Stabilize framerates, cut input lag, and clean up config bloat in one click.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://github.com) [![Category](https://img.shields.io/badge/Type-Optimizer-green)](https://github.com) [![License](https://img.shields.io/badge/License-MIT-yellow)](https://github.com)

</div>

<img src="ApexLegends.png" alt="Apex Legends Optimizer Interface" width="100%">

Your frame times spike during third-party fights and you lose the gunfight before you even see the enemy. This tool strips out unnecessary background processes, applies proven launch options, and locks your config to a performance-first state. You get consistent 144+ FPS on mid-range hardware and smoother tracking when it matters.

## 🚀 Quick start

1. Download the archive from the section at the bottom of this page.
2. Extract the folder to your desktop or a dedicated tools directory.
3. Close Apex Legends completely (check Task Manager).
4. Right-click `Install.exe` and select **Run as administrator**.
5. Click "Apply Preset" and launch the game.

No compiler. No driver. No source code to build.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows may flag unsigned executables. Click "More info" > "Run anyway" or add the folder to your exclusion list.
*   **VC++ Redistributable:** If the tool refuses to start, install the latest [Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170).
*   **Close Overlays:** Disable Discord Overlay, MSI Afterburner, RivaTuner, and NVIDIA GeForce Experience overlays. They inject hooks that cause stutter.
*   **Display Mode:** Use **Borderless Windowed** or **Fullscreen** exclusively. Windowed mode introduces DWM latency that no software can fix.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🧹 **Config Cleanup** | Removes 50+ redundant lines from `video.txt` and `profile.cfg` that cause parsing delays. |
| 🚀 **Launch Options** | Applies `-high -threads X -malloc system` based on your core count automatically. |
| 📉 **Input Lag Reduction** | Disables mouse acceleration and raw input buffers for 1:1 movement tracking. |
| 🌐 **Network Tweaks** | Sets TCP/UDP buffer sizes to optimal values for Apex's netcode tick rate. |
| 🎨 **Graphics Lock** | Forces low-latency rendering modes and disables V-Sync at the driver level. |
| 💾 **Backup System** | Saves your original config files with a timestamp before making any changes. |

## ⚙️ Settings that matter

*   **Thread Count:** The tool auto-detects your physical cores. Do not manually set this higher than your physical core count, or you will introduce context-switching overhead.
*   **Mouse Polling Rate:** Ensure your mouse is set to 1000Hz or 2000Hz in its own software. This tool assumes a standard 1ms report rate.
*   **NVIDIA Reflex:** If you have an NVIDIA GPU, the tool enables Reflex Low Latency mode. If you use AMD, it disables pre-rendered frames to achieve a similar effect.

## 🙋 Who it's for

*   **144Hz+ Monitor Users:** You need stable frame times, not just high average FPS, to prevent tearing and stutter.
*   **Low-End PC Gamers:** You struggle to maintain 60 FPS in hotzones like Fragment East or Skyhook.
*   **Competitive Players:** You want every millisecond of input delay removed so your crosshair placement feels instant.

## 📋 Requirements

| Component | Requirement |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 |
| **Runtime** | Visual C++ 2015-2022 Redistributable |
| **Rights** | Administrator privileges required for config editing |
| **Anti-Cheat** | Works alongside Easy Anti-Cheat (user-space file edits only) |
| **Disk** | < 10 MB free space |

> ⚠️ **Note:** Anti-cheat systems update frequently. This tool modifies local configuration files only. It does not inject code into the game process. However, always test new settings on an account you can afford to lose.

## 💡 Tips

*   **Restart After Applying:** Some launch options only take effect after a full system reboot or at least a game restart.
*   **Update Drivers:** This tool optimizes software settings. It cannot fix outdated GPU drivers. Keep them current.
*   **Check Background Apps:** Even with optimizations, Chrome tabs with hardware acceleration enabled can steal GPU cycles. Close them.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool edits local text files (`video.txt`, `autoexec.cfg`) and Windows registry keys related to performance. It does not inject DLLs, read game memory, or interact with Easy Anti-Cheat directly. Thousands of players use similar config cleaners. However, use at your own risk.
</details>

<details>
<summary>Why does Windows Defender flag it?</summary>
The executable is unsigned. Microsoft SmartScreen flags unknown unsigned apps. It is a false positive. Add the folder to your exclusions to prevent deletion.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. It needs to write to your Documents folder (where Apex configs live) and modify network registry keys. Without admin rights, the changes will fail silently.
</details>

<details>
<summary>Will this survive a game update?</summary>
Mostly yes. Launch options persist. However, major engine updates may reset `video.txt`. You can re-run the tool after any update to re-apply the preset.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Not in the current build. It uses a single, community-tested "Competitive" preset designed for maximum FPS and minimum latency.
</details>

<details>
<summary>Where are my backups stored?</summary>
In the `backups` folder inside the tool's directory. Each run creates a new timestamped folder. Restore manually by copying files back to your Apex documents folder.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Game crashes on launch** | Restore your backup from the `backups` folder. One of the launch options may conflict with your specific hardware. |
| **FPS didn't improve** | Check if your GPU is thermal throttling. Software tweaks cannot fix hardware overheating. Clean your dust filters. |
| **Mouse feels weird** | You likely had custom mouse acceleration. The tool disables it. Go to Windows Mouse Settings and ensure "Enhance pointer precision" is OFF. |

## 📥 Download

1. Scroll to the link below.
2. Click the button to get the ZIP archive.
3. Extract and run.

👉 **[Get the latest build](https://apex.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial community project. Not affiliated with, endorsed by, or connected to Respawn Entertainment or Electronic Arts.
