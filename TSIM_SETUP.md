# TSim Setup for Lab 1

This document explains how to use the locally built TSim simulator for Lab 1.

## Quick Start

### Option 1: Use the convenient run script
```bash
# Run with default speeds (5, 10, 20)
./run_lab.sh

# Run with custom speeds
./run_lab.sh 3 7 15
```

### Option 2: Manual setup
1. **Run the setup script** (for current session only):
   ```bash
   source ./setup_tsim.sh
   ```

2. **Test the simulator**:
   ```bash
   tsim Lab1.map
   ```

3. **Run your Lab 1**:
   ```bash
   java -cp bin Main Lab1.map 5 10 20
   ```

## What Was Installed

- **TSim binary**: `tsim-0.84/world/usr/local/bin/tsim`
- **Resource files**: `tsim-0.84/world/usr/local/share/tsim/`
  - Maps: `maps/` directory with sample maps (map-1 through map-7)
  - Bitmaps: `bitmaps/` directory with graphics
  - Sounds: `sounds/` directory with audio files

## Available Commands

- **Run with your map**: `tsim Lab1.map`
- **Run with sample maps**: `tsim tsim-0.84/world/usr/local/share/tsim/maps/map-1`
- **Get help**: `tsim --help`
- **Check version**: `tsim --version`

## Making TSim Available Permanently

To make TSim available in all terminal sessions, add these lines to your `~/.zshrc`:

```bash
export PATH="/Users/qrutz/dit392-principles-of-concurrent-programming/trainspotting/tsim-0.84/world/usr/local/bin:$PATH"
export TSIM_RESOURCE_DIR="/Users/qrutz/dit392-principles-of-concurrent-programming/trainspotting/tsim-0.84/world/usr/local/share/tsim"
```

Then reload your shell:
```bash
source ~/.zshrc
```

## Troubleshooting

### Bitmap File Errors
If you get errors like "Error reading bitmap file //usr/local/share/tsim/bitmaps/HorizontalCar":
- The setup script automatically creates symlinks to fix this
- If you still get this error, run: `sudo ln -sf "$(pwd)/tsim-0.84/world/usr/local/share/tsim"/* /usr/local/share/tsim/`

### XQuartz Issues
If you get X11-related errors when running tsim:
1. Make sure XQuartz is installed: `brew list | grep xquartz`
2. If not installed: `brew install xquartz`
3. You may need to log out and back in after installing XQuartz
4. Start XQuartz manually if needed

### Permission Issues
If you get permission errors, make sure the tsim binary is executable:
```bash
chmod +x tsim-0.84/world/usr/local/bin/tsim
```

## Building from Source (if needed)

If you need to rebuild tsim:

```bash
cd tsim-0.84
./configure LIBS="-largp" CPPFLAGS="-I/opt/X11/include -I/opt/homebrew/include" LDFLAGS="-L/opt/X11/lib -L/opt/homebrew/lib"
make
make install DESTDIR=$PWD/world
```

## Notes

- TSim was built specifically for ARM64 Mac (Apple Silicon)
- All dependencies (XQuartz, argp-standalone) are installed via Homebrew
- The installation is local to this project directory and doesn't require root privileges

