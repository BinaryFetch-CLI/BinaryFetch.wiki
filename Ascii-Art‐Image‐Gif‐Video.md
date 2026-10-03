## Images, GIFs, Videos and ASCII Art in Windows Terminal
<img width="529" height="332" alt="Recording 2026-10-03 120325" src="https://github.com/user-attachments/assets/83f089ca-51f6-4542-bf1f-824c5d8a081a" />

BinaryFetch **v1.8 and later** officially supports **images, GIFs, videos and ASCII art** in Windows Terminal, and it is easy to customize.

### How to customize

1. Open the configuration file:

```
   C:\Users\Public\BinaryFetch\BinaryFetch_Config.jsonc
```

2. Find the `art` section.
3. Enable the one you want and set its path.

### Config preview

The section looks similar to this:

```jsonc
// Define any color name you want here — no limit.
// Supported formats(3): "#RRGGBB","R,G,B","\u001b[...m"
// "RESET"  -> special value, always resets terminal color
"colors": {
// Bitsmooth Lite: softened/pastel versions of the base palette 
"red":            "#F2726B",
"green":          "#3ECF8E",
"yellow":         "#F2C063",
"blue":           "#60A5FA",
"magenta":        "#C084FC",
"cyan":           "#5EEAD4",
"white":          "#E5E7EB",

// Bright variants: same hues, lifted for emphasis/highlights 
"bright_red":     "#F8A39D",
"bright_green":   "#7EE2B8",
"bright_yellow":  "#F6D68E",
"bright_blue":    "#93C5FD",
"bright_magenta": "#D8B4FE",
"bright_cyan":    "#99F6E4",
"bright_white":   "#F9FAFB",

"reset":          "RESET",

// New terminal-panel colors 
"purple":         "#A78BFA",
"amber":          "#F2C063",
"orange":         "#F2924B",
"muted":          "#7D8491",
"muted_2":        "107, 119, 122",
"fg_dim":         "#C9CDD3"
},
"ascii_color_prefixes": {
  // Colors used by $N placeholders inside BinaryArt.txt.
  // Not limited to $1-$15 — add as many as you want.
  // Each value supports the same 3 formats as "colors" above,
  // PLUS you can reference a name already defined in "colors".
  "show_colors": true,
  "$1":  "#F2726B",
  "$2":  "46,207,142",
  "$3":  "cyan",
  "$4":  "\u001b[35m",
  "$5":  "magenta",
  "$6":  "cyan",
  "$7":  "white",
  "$8":  "#F2726B",
  "$9":  "#3ECF8E",
  "$10": "#F2C063",
  "$11": "#60A5FA",
  "$12": "#C084FC",
  "$13": "#5EEAD4",
  "$14": "#E5E7EB",
  "$15": "RESET"
},
// Global emoji control. style: "auto"/"color"/"text", enabled:false hides them
"emoji": {
  // NOTE: "text"/"color" are requests only — some glyphs (e.g. 🧿) have no
  // font fallback and will still render in color. Use "mono" for a guaranteed flat look.
    "enabled": false,
    "style": "color"
},
"art": {

    //Note:  till v1.8, Linux doesn't support image\video\gif   

    //Note: if you enable all three of them (gif,image,ascii) together
    //      it won't work, BinaryFetch will render them based on priority
    //      priority:  (Video > Gif > Image > Ascii Art)
    "Ascii_Art": {
      "enabled": true,
      "padding_up": 0,
      "padding_left": 0,
      "padding_right": 0
    },
    // Windows paths need DOUBLE backslashes ("\\") because a single
    // backslash is a JSON escape character. Forward slashes ("/")
    // This rule applies for both Image & Gif
    // "G:/screenshot/sky.jpg"     -> valid
    // "G:\\screenshot\\sky.jpg"   -> valid
    // "G:\screenshot\sky.jpg"     -> invalid
    "Image": {
      "enabled": false,
      "image_path": "G:\\screenshot\\hisky.jpg",
      "image_size_percentage": 47,
      "padding_up": 1,
      "padding_left": 0,
      "padding_right": 1
    },
    "Video": {
    "enabled": false,
    "video_path": "H:\\H_downloads\\test.mkv",
    "flip_vertical": false,
    "fps": 60,
    "image_size_percentage": 100,
    "padding_up": 1,
    "padding_left": 0,
    "padding_right": 1,
    "loop": true,
    "cell_width_px": 0,
    "cell_height_px": 0
   },
    "Gif": {
      // Gif uses Live render, use Ctrl + c to escape
      "enabled": false,
      "gif_path": "G:\\gif\\test.gif",
      "image_size_percentage": 200,
      "padding_up": 1,
      "padding_left": 0,
      "padding_right": 1,
      "loop": true,
      "viewer_mode": true,
      "speed_multiplier": 1.0,
      "max_frames": 0
    }
  },
```