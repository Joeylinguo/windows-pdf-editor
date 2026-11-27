# PDF Arranger on macOS

## Run with Nix  

To use windows-pdf-editor on macOS, is suggested to use [Nix](https://nixos.org/), which already provides [windows-pdf-editor package](https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/pd/windows-pdf-editor/package.nix). 

### Install Nix on macOS

If this is your first time using Nix on macOS, it's recommended to use [Determinate Nix Installer](https://github.com/DeterminateSystems/nix-installer). Just type this one-liner command in terminal:  
```
curl --proto '=https' --tlsv1.2 -sSf -L https://install.determinate.systems/nix | sh -s -- install
```

Instead of [Determinate Nix Installer](https://github.com/DeterminateSystems/nix-installer), you can also use [Official Nix Installer](https://nixos.org/download/#nix-install-macos):  
```
sh <(curl -L https://nixos.org/nix/install)
```

### Run windows-pdf-editor Ad hoc
After installation, run `nix-shell -p windows-pdf-editor --run windows-pdf-editor` in terminal to launch windows-pdf-editor. Nix will download windows-pdf-editor and its dependencies to `/nix`.

### Add windows-pdf-editor to Applications
You may consider set up [nix-darwin](https://github.com/LnL7/nix-darwin).

## Run windows-pdf-editor manually
If you want to run windows-pdf-editor without nix, you can install dependencies manually ([Homebrew](https://brew.sh/) / [MacPort](https://www.macports.org/) / etc.). 

You'll need
1. [GTK3](https://docs.gtk.org/gtk3/)  
2. [gettext](https://www.gnu.org/software/gettext/)  


After installation, set two environment variables:  
1. `GSETTINGS_SCHEMA_DIR`:  The file `$GSETTINGS_SCHEMA_DIR/org.gtk.Settings.FileChooser.gschema.xml` should exist.  
2. `DYLD_LIBRARY_PATH`: The file `$DYLD_LIBRARY_PATH/libintl.8.dylib` should exist.  

Finally, you can run
```
./setup.py build
python3 -m windows-pdf-editor
```

