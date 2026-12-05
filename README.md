# IPA Decrypt Helper

A small desktop app that puts a point-and-click front end on [ipadecrypt](https://github.com/londek/ipadecrypt). Search the App Store by name, queue up the apps you want, and decrypt them in one go. The decrypted `.ipa` files are saved to your Downloads folder and can be handed off to your phone.

> **Unofficial.** This project is not affiliated with Apple, Anthropic or the ipadecrypt author. It does not decrypt anything itself: it runs `ipadecrypt` for you. See [Legal](#legal-and-responsible-use) before using it.

<!-- Add a screenshot here: ![Main window](docs/screenshot.png) -->

## Features

- **Search** the App Store by name, with app icons, developer, version and download size.
- **Queue** apps with a single click. The queue survives new searches, so you can search for one app, add it, then search for another.
- **Batch decrypt** everything in the queue. If one app fails, the rest continue and the failed one stays queued so you can retry.
- **Preview** screenshots and open the app's App Store page (for videos and the full description).
- **Save to your Downloads folder** (or any folder you pick).
- **Hand off to your phone** in one of three ways:
  - **Phone Link:** opens File Explorer with the file selected and launches Phone Link, so you can drag the file across.
  - **SSH/SFTP:** copies the file straight to a jailbroken iPhone, with an optional install using `appinst`.
  - **Just save:** keep the file on your PC.
- **Desktop and Start menu shortcut** with its own icon, which you can pin to the taskbar.
- **Extra flags box** to pass any `ipadecrypt decrypt` option your version supports.

## Requirements

| What | Why |
| --- | --- |
| Windows | The tested platform. Phone Link hand-off and the shortcut button are Windows-only. |
| [Python 3.9+](https://www.python.org/downloads/) | Runs the app from source, or builds the `.exe`. Use the python.org installer so `tkinter` is included, and tick **Add python.exe to PATH**. Not needed if you use the prebuilt `.exe`. |
| [ipadecrypt](https://github.com/londek/ipadecrypt) | Does the actual decrypting. Tested with `0.9.0-rc.5`. Run `ipadecrypt bootstrap` once before using this app. |
| A jailbroken iPhone | Required by `ipadecrypt` itself. It must be on, unlocked and reachable during each decrypt. |
| `paramiko` (optional) | Only for SSH mode. The app offers to install it the first time you use SSH mode. |

The phone you set up with `ipadecrypt bootstrap` is the one that does the decrypting. The phone you *send files to* can be a different one.

## Setup

1. **Set up ipadecrypt first.** Follow its README, then run it once from a terminal:
   ```
   ipadecrypt bootstrap
   ```
   This signs in to the App Store and prepares your jailbroken device. This app never sees your Apple ID or password; `ipadecrypt` handles that and stores its own credentials.
2. **Download this project** (the `ipadecrypt_gui.py` and `Start.bat` files) into one folder.
3. **Double-click `Start.bat`**, or run:
   ```
   python ipadecrypt_gui.py
   ```
4. The app looks for `ipadecrypt` on your `PATH`, in `%USERPROFILE%\go\bin`, and for any `ipadecrypt*.exe` in your Downloads folder. If it can't find it, use **Browse** next to the *ipadecrypt* box.

### Option: use the prebuilt `.exe` (no Python needed)

If you'd rather not install Python, download **`IPA Decrypt Helper.exe`** from the [Releases](../../releases) page and double-click it. You still need to set up `ipadecrypt` first (step 1 above). Everything else works the same as the Python version, and SSH support is built in.

Windows or your antivirus may warn about the file, because unsigned programs packaged with PyInstaller are often flagged. If you don't want to trust a prebuilt file, [build it yourself](#building-the-exe-yourself) from the source in this repo.

## Usage

1. Type an app name and press **Enter**.
2. **Click** the apps you want. A ✔ means the app is in the queue. Click again to remove it. Double-click a row to preview its screenshots.
3. Choose what happens after decrypting (**After decrypting**).
4. Click **Decrypt everything in the queue**. Progress shows in the log and the status bar.
5. Finished apps leave the queue. Files appear in your save folder, named by `ipadecrypt` (by default `<bundleID>_<version>.decrypted.ipa`).

### Pin it to the taskbar

Click **Create Desktop / Start menu shortcut**. Then open the Start menu, find *IPA Decrypt Helper*, right-click it and choose **Pin to taskbar**. Windows does not let programs pin themselves. Don't move the folder (or the `.exe`) afterwards. If you do, click the button again. You can also create the shortcuts from a terminal with `python ipadecrypt_gui.py --install-shortcut`, or `"IPA Decrypt Helper.exe" --install-shortcut` for the `.exe`.

### Phone Link mode

Phone Link has no public interface for sending files, so the app can only get you most of the way: it saves the file, opens File Explorer with it selected, and launches Phone Link. You then drag the file onto the Phone Link window. When you decrypt several apps, Explorer pre-selects only the first file, so select the others yourself.

Note that Phone Link's file transfer may not work with iPhones at all. If it doesn't for you, use SSH mode or copy the files another way.

### SSH mode

For a jailbroken iPhone with OpenSSH installed. Enter the phone's IP address, user (`root`) and password. Files go to `/var/mobile/Documents/ipadecrypt_gui/` on the phone. Tick *SSH mode: also install it on the phone (appinst)* to install the app after copying. This replaces the installed copy, so use it carefully, and it needs `appinst` on the phone.

## Settings and where things are stored

- Preferences are saved to `~/.ipadecrypt_gui.json`: country, phone IP, user, port, mode, extra flags, `ipadecrypt` path and save folder.
- **Your SSH password is never saved.** You re-enter it each time you start the app.
- The generated app icon is written next to the script (or the `.exe`) as `ipadecrypt_gui.ico`.
- `ipadecrypt` keeps its own configuration in `~/.ipadecrypt`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `ipadecrypt` isn't found | Use **Browse** to select the `.exe`, or put it on your `PATH`. |
| `unknown flag` in the log | The *Extra ipadecrypt flags* box contains a flag your version doesn't support. Clear it or check `ipadecrypt decrypt --help`. |
| Decrypt fails right away | Check the phone is on, unlocked and jailbroken. Dopamine needs to be re-jailbroken after every reboot. Re-run `ipadecrypt bootstrap` if you changed phones or passwords. |
| App is "not available to your Apple ID" | The Apple ID used in `bootstrap` must be able to download the app. Get the app once on that account first. |
| SSH mode can't connect | Make sure OpenSSH is installed and running on the phone, you're on the same network, and the password is correct. |
| Antivirus or SmartScreen blocks the `.exe` | This is common for unsigned PyInstaller programs. Build it yourself from source, or run the Python version instead. |
| Icons don't appear | They load in the background and are purely cosmetic. A blocked connection to Apple's image servers can leave them blank. |
| No `.ipa` appears | The log shows the exact `ipadecrypt` command that ran. Run it yourself in a terminal to see the full output. |

## How it works

- App search uses Apple's public [iTunes Search API](https://performance-partners.apple.com/search-api). Nothing is sent to anyone else.
- Decrypting is `ipadecrypt decrypt <App Store ID>`, run in your save folder, with the output captured into the log.
- The optional phone transfer uses SFTP via `paramiko` over your local network.

## Building the `.exe` yourself

You need Windows and [Python 3.9+](https://www.python.org/downloads/) (with tkinter) on the build machine only.

1. Put `build_exe.bat` and `ipadecrypt_gui.py` in the same folder.
2. Double-click `build_exe.bat`. It installs PyInstaller and paramiko, creates the icon, and builds the app.
3. Your program is at `dist\IPA Decrypt Helper.exe`. You can copy that single file anywhere.

Or run the same steps by hand:

```
python -m pip install --upgrade pyinstaller paramiko
python -c "import ipadecrypt_gui as g; g.ensure_icon()"
python -m PyInstaller --noconfirm --clean --onefile --windowed --name "IPA Decrypt Helper" --icon ipadecrypt_gui.ico --hidden-import paramiko ipadecrypt_gui.py
```

## Known limitations

- The `.exe` is built with PyInstaller and has had less testing than the Python version. If it misbehaves, try the Python version and open an issue.
- Only tested on Windows. The window is built with `tkinter`, so it may run elsewhere, but Phone Link and shortcuts are Windows-only.
- Preview videos aren't available from Apple's search data, so the video button opens the App Store page in your browser.
- The output file name and options depend on your `ipadecrypt` version.
- SSH mode accepts the phone's host key without asking, which is reasonable on your own network but not on an untrusted one.

## Legal and responsible use

Decrypting an app removes its copy protection. Use this only on apps you are entitled to use, for purposes such as security research, interoperability, backups and analysis of your own software, and follow the laws where you live and the terms of the services you use. Do not share or redistribute decrypted apps. They are still the developers' copyrighted software. The authors and contributors take no responsibility for how this tool is used.

## Credits

- [londek/ipadecrypt](https://github.com/londek/ipadecrypt) does all the real work. Please star it and read its documentation.
- Search data comes from Apple's iTunes Search API.

## License
MIT License

Copyright (c) [year] [fullname]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

