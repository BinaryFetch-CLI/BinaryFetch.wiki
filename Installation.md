
<img width="1433" height="735" alt="Screenshot 2026-10-03 120025" src="https://github.com/user-attachments/assets/b95a4cf7-f97e-4a06-add0-523573f55c1d" />


# Installation (winows)

This page covers installing BinaryFetch on Windows.

## Requirements

- Windows 10 or 11, 64-bit
- Administrator rights (the installer adds BinaryFetch to the system PATH)
- Optional: a terminal with Sixel support for image, GIF and video art, such as Windows Terminal 1.22 or newer. See [[Terminal-Compatibility]].

> [!NOTE]
> BinaryFetch works in any terminal without Sixel support. You simply use ASCII art instead of images, GIFs and videos.

## Install

1. Open the [Releases page](https://github.com/BinaryFetch-CLI/BinaryFetch/releases) and download the latest `BinaryFetch-vX.X-Setup.exe`.
2. Run the installer and accept the license.
3. Finish the wizard. By default BinaryFetch is installed to `C:\Program Files\BinaryFetch`, and shortcuts are added to the Start menu and the desktop.
4. Open a **new** terminal window and run:

```
binaryfetch
```

> [!IMPORTANT]
> Use a new terminal window. Terminals that were already open do not see the updated PATH.

> [!TIP]
> If `binaryfetch` is still not found in a new terminal, sign out and back in, or restart Windows. See [[Troubleshooting]].

## Silent install

For scripted or unattended installs, use the standard installer switches:

```
BinaryFetch-vX.X-Setup.exe /VERYSILENT
```

Use `/SILENT` instead to show a progress window without prompts.

## What the installer changes

| Item | Location |
|---|---|
| Program | `C:\Program Files\BinaryFetch\BinaryFetch.exe` |
| PATH | the install folder is added to the system PATH |
| Configuration and ASCII art | `C:\Users\Public\BinaryFetch\` (created on first run) |

## Next steps

- [[Quick-Start]]
- [[Updating-and-Uninstalling]]