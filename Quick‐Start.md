# Quick Start

This page gets you from a fresh install to a customised setup in a few minutes.

## 1. Run BinaryFetch

Open a new terminal and run:

```
binaryfetch
```

On the first run, BinaryFetch creates its configuration folder and default files in `C:\Users\Public\BinaryFetch\`:

- `BinaryFetch_Config.jsonc`: all settings
- `BinaryArt.txt`: the ASCII art shown by default

## 2. Open the configuration file

```
notepad C:\Users\Public\BinaryFetch\BinaryFetch_Config.jsonc
```

The file uses the `.jsonc` format, which allows `//` comments. Most options have a comment explaining them. Save the file and run `binaryfetch` again to see your changes.

> [!TIP]
> If you break the file by mistake, delete it and run `binaryfetch` again. A fresh default config is created automatically.

## 3. Choose what appears beside your system info

The `art` section controls the picture or art shown next to the information. Each type has its own `enabled` setting:

```jsonc
"art": {
  "Ascii_Art": { "enabled": true },
  "Image":     { "enabled": false, "image_path": "C:/Pictures/logo.png" },
  "Video":     { "enabled": false, "video_path": "C:/Videos/clip.mp4" },
  "Gif":       { "enabled": false, "gif_path":   "C:/Pictures/loop.gif" }
}
```

Only one type is drawn at a time. If you enable more than one, BinaryFetch uses this priority:

```
Video  >  Gif  >  Image  >  Ascii Art
```

> [!WARNING]
> Windows paths in JSON need double backslashes (`"C:\\Pictures\\logo.png"`). A single backslash is invalid. Forward slashes (`"C:/Pictures/logo.png"`) also work and are easier.

## 4. Edit the ASCII art

Open `C:\Users\Public\BinaryFetch\BinaryArt.txt` in any text editor and replace the art. Colours use `$1` to `$15` codes, for example `$1` for red and `$15` to reset.

## 5. Images, GIFs and video need a Sixel terminal

If you enable Image, Gif or Video and nothing appears, your terminal probably lacks Sixel support. See [[Terminal-Compatibility]].

> [!NOTE]
> Image, GIF and video art are Windows-only for now. The Linux build supports ASCII art only.

## Next steps

- [[Updating-and-Uninstalling]]
- [[Troubleshooting]]