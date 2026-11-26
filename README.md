# Installing ClippingPro Desktop

ClippingPro Desktop finds the best moments in a stream video and makes upright clips with captions, for Instagram
Reels, YouTube Shorts and TikTok. It runs on Windows 10 and 11, and on macOS 13.4 or later.

## Download

Open the newest release: https://github.com/CommandMindi/clippingpro-downloads/releases/latest

Under **Assets**, pick one file:

- **Windows:** `ClippingPro-Desktop-Setup-` and the version, ending `.exe`.
- **Mac with an Apple chip:** the file ending `-arm64.dmg`.
- **Mac with an Intel chip:** the file ending `-x64.dmg`.

Not sure which Mac you have? Apple menu, then **About This Mac**:

- If it says **Chip: Apple M1** (or M2, M3, M4 and so on), pick `-arm64.dmg`.
- If it says **Processor** and then something with **Intel**, pick `-x64.dmg`.

Ignore the other files (`latest.yml`, `latest-mac.yml`, `SHA256SUMS.txt`, `SOURCES.txt` and the source archives).
The app uses some of them for updates.

## Install on Windows

The app is not signed with a paid certificate, so Windows warns you once. This is expected.

1. Your browser may hold the download back. In Edge, if it says the file "isn't commonly downloaded": press the
   **⋯** beside it, press **Keep**, then **Show more**, then **Keep anyway**.
2. Double-click the downloaded `.exe` (in your Downloads folder).
3. Windows shows a blue box: **Windows protected your PC**. Press **More info**.
4. Press **Run anyway**.
5. The app installs by itself and opens. There is no administrator question: it is installed for your Windows
   user only. It puts shortcuts on the Desktop and in the Start menu.

If you see anything else, stop, take a picture of the screen and send it to whoever sent you the link.

**Smart App Control.** On some new Windows 11 PCs, Smart App Control is turned on. It blocks unsigned apps like this
one with no "Run anyway" button. The only way round it is to turn Smart App Control off (Windows Security, then
**App & browser control**). Once it is off, on most PCs it cannot be turned back on without resetting Windows. Decide for
yourself whether that is worth it before you do it.

**Antivirus.** Security software may hold back or remove the app's bundled downloader (`yt-dlp.exe`). If the app
says a program is missing, allow it in your security software and reinstall the app.

## Install on a Mac

The app is not signed with a paid Apple certificate, so the Mac refuses to open it the first time, and you allow it
once. Because every Mac update is a new download, you do this again for each new version.

1. Open the downloaded `.dmg` (in your Downloads folder). A window opens with the app in it.
2. Drag **ClippingPro Desktop** into the **Applications** folder.
3. Close that window. In Finder's sidebar, press the eject button beside "ClippingPro Desktop".
4. Open the **Applications** folder in Finder. Always open the app from there, not from the disk image.

Then, on **macOS 15 or later**:

5. Double-click **ClippingPro Desktop**. The Mac says "ClippingPro Desktop" Not Opened, Apple could not verify it.
   Press **Done**. (Do not press Move to Trash.)
6. Open the Apple menu, then **System Settings**, then **Privacy & Security** (on the left).
7. Scroll down to **Security**. You see a line saying "ClippingPro Desktop" was blocked. Press **Open Anyway**.
   (This button only appears after a first try to open the app, and for about an hour after it. If it is not there,
   go back to step 5.)
8. The Mac asks again. Press **Open Anyway**.
9. Type your Mac's password, or use Touch ID.

On **macOS 13.4 to 14**:

5. Hold the Control key and click **ClippingPro Desktop** in Applications. Choose **Open**.
6. The Mac asks if you are sure. Press **Open**.

From then on that version opens normally.

If instead the Mac says the app "is damaged and can't be opened", do not try to fix it yourself: tell whoever sent
you the link.

If you see anything else, stop, take a picture of the screen and send it to whoever sent you the link.

## First use

- ClippingPro Desktop keeps everything in one library folder: **ClippingPro Desktop** in your **Movies** folder on a
  Mac, and **ClippingPro** in your **Videos** folder on Windows. Your downloaded videos, clips and exports go there.
  You can choose another place in Settings.
- To turn speech into captions it needs a speech model. Open **Settings**, and under **Speech model** press
  **Download (148 MB)**. This happens once. It is saved in the library folder.
- The app connects to the internet only to download the videos you add, to download the speech model and the
  downloader's updates, and to check this page for new versions. It sends nothing about you or what you do.
- You make the moments file yourself in the Claude app with the transcript the app saves. The app never talks to
  Claude. Whoever sent you the link also sends you the `clippingpro-moments` skill to add to the Claude app; with it,
  Claude knows what the moments file must look like.

## Updates

- **Windows:** the app checks when it opens and once a day, and downloads a new version by itself, with no warning.
  It then says "Version … is ready. Restart to update now, or it installs when you quit."
- **Mac:** the app checks the same way. When there is a new version it says so, with a **Download** button. That
  opens the release page: download the new `.dmg`, quit the app, then drag the app into Applications
  again, and press **Replace** when asked. Then allow it once more, as in the install steps above.

## Uninstall

Uninstalling removes the app only. Your library folder (videos, clips and exports) and the app's settings are kept.
Delete the library folder yourself if you want it gone.

- **Windows 11:** Start, then **Settings**, then **Apps**, then **Installed apps**. Find ClippingPro Desktop, press
  the **⋯** beside it, then **Uninstall**, then **Uninstall** again.
- **Windows 10:** Start, then **Settings**, then **Apps** (it opens on **Apps & features**). Press ClippingPro
  Desktop in the list, then **Uninstall**, then **Uninstall** again.
- **Mac:** open **Applications** and drag **ClippingPro Desktop** to the Trash.

## Your responsibility

You are responsible for having the right to clip and post every video you use. The app does not check.

## Source code of bundled programs

The app carries FFmpeg and yt-dlp, which are under the GNU GPL. Their source code is attached to every release,
beside the installers (`SOURCES.txt` lists it). Licence texts for everything in the app are in the app, under
Settings, then Acknowledgements.
