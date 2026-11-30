# Program Manager

A lightweight, cross-platform desktop launcher inspired by the classic Windows 3.1 **Program Manager**, built from the ground up in C++ and Qt5. 

Organize applications, scripts, games, and documents into movable MDI group windows with snap-to-grid icons, persistent `progman.ini` layouts, and system tray integration—without relying on modern desktop clutter.

![Program Manager Screenshot](docs/progman.png)

> **Important: Program Manager Organizes Links, Not Copies**<br>
> Dragging a file, folder, or program into a group only creates a shortcut pointing to its original location on your drive.<br>
> **Do not** drag a program or folder into Program Manager and then delete the original from your computer—if you delete the source file or folder, it will be gone from your system and the link in Program Manager will no longer work.
<br>

## Features

* **Classic MDI Group Windows:** Organize shortcuts into individual, resizable sub-windows inside an MDI workspace (`QMdiArea`) with accidental-close protection.
* **Drag-and-Drop Support:**
  * Drag files, folders, or shortcuts directly from your desktop or file manager into any group.
  * Automatically resolves chained Windows shortcuts (`.lnk`) and Linux symbolic links down to the real target path.
  * Parses Linux `.desktop` files to extract display names, `Exec` command-line arguments, and theme icons.
* **Custom "Open With" Overrides:** Launch non-executable files (such as `.conf` files for DOSBox-Staging) directly with a specified program.
* **Icon Extraction & Picker:** Browse and extract embedded multi-icon resources from Windows `.exe` and `.dll` files, or use Linux icon themes and standalone image formats (`.png`, `.svg`, `.ico`, `.xpm`).
* **Customizable Grid & Fonts:** Adjust icon font sizes and horizontal/vertical icon grid spacing on the fly, with automatic snap-to-grid alignment across groups.
* **Portable `progman.ini` Persistence:** Saves window geometry, group positions, icon grid coordinates, and custom launch settings to a local `progman.ini` file immediately upon changes.
* **System Tray Integration:** Minimizes cleanly to the system tray on close (`X`) for quick single-click or double-click access.

## Building from Source

### Ubuntu / Debian (Qt5)

1. Install the Qt5 development packages:
   ```bash
   sudo apt update
   sudo apt install build-essential qt5-qmake qtbase5-dev
   ```

2. Build the project:
   ```bash
   qmake ProgramManager.pro
   make -j\$(nproc)
   ```

3. Run the application:
   ```bash
   ./ProgramManager
   ```

### Windows (Cross-Compiling via MXE on Linux)

To build a standalone 64-bit Windows `.exe` with static Qt libraries using [MXE](https://mxe.cc):

1. Ensure `qtbase`, `qtwinextras`, `qtimageformats`, and `qttools` are built for `x86_64-w64-mingw32.static`.
2. Run `qmake` and `make`:
   ```bash
   x86_64-w64-mingw32.static-qmake-qt5 ProgramManager.pro
   make -j\$(nproc)
   ```
3. The standalone executable will be generated in the `release/` directory.

## Usage Tips

* **Create a Group:** Right-click anywhere on the empty workspace background and select **New Group...** (or use **Options → New → Group**).
* **Add Items:** Drag and drop files into a group window, or right-click inside a group and select **New Item...**.
* **Edit Launch Settings:** Right-click any icon and choose **Properties...** to change its title, target command, **Open With** helper, or icon.
* **Spacing & Readability:** Use **Options → Icon Font Size...** and **Options → Icon Grid Spacing...** to tune icon density and label padding.

## License

This project is open source. See the [LICENSE](LICENSE) file for details.
