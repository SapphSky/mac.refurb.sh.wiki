Welcome to the mac.refurb.sh wiki!

# Introduction

# Getting Started
1. Enter Recovery Mode on the target device.
2. Connect to the Internet.
3. Open Terminal and enter the following command:
```bash
curl -fsSL https://mac.refurb.sh | bash
```

This will run a script to download dependencies for the user interface and binaries that might be missing from the OS.
* [charmbracelet/gum](https://github.com/charmbracelet/gum) - Shell script glamour
* miau - Our disk image containing required macOS binaries, *if* we find some missing

Once the script is complete, it will display the Main Menu.
