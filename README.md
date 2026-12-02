# GoTerm 1.19.3

A Telnet / SSH / RLogin BBS terminal modelled on SyncTERM, with a built-in FTP/FTPS/SFTP two-panel file manager.
Windows (x64, x86, arm64), Linux (x64, x86, arm64, arm; window and terminal versions) and Android.
Written in Go (standard library plus vendored x/crypto, x/sys and small audio/image decoders).

## Download
Latest release: **https://github.com/mro-1337/goterm/releases/latest**

The same zips are in this folder: `goterm-1.19.3-windows-x64.zip`, `-windows-x86.zip`, `-windows-arm64.zip`,
`-linux-x64.zip`, `-linux-x86.zip`, `-linux-arm64.zip`, `-linux-arm.zip` and `goterm-1.19.3-source.zip`.
Each program zip has the program(s) plus USER_GUIDE.md, CHANGELOG.md, README.md and NOTICE.md.
Android: https://github.com/mro-1337/goterm.android/releases/latest (the APK).

GoTerm updates itself: press **F9** on the dialing directory (or let it check at start-up) and choose Update.
Versions before 1.19.0 cannot do this, so install 1.19.x by hand once.

## Features
16 / 256 / truecolor ANSI, sixel and JPEG XL graphics, RIPscrip graphics (off by default), ANSI music and bell,
CP437 fonts with optional 9-dot cells, ICE colors, blink, scrollback, tabs, ZMODEM (auto-detected) and
XMODEM/YMODEM, dialing directory with web import, SyncTERM audio APC (MP3/FLAC/Ogg/WAV), select / copy / paste,
optional BBS mouse, fullscreen, editable palettes and interface themes (Midnight Cyan by default).

## Dialing directory
`Enter` dial · `Ins/A` add · `E` edit · `C` copy · `Del` remove · `/` find · `S` sort · `D` remove duplicates ·
`U` import a list (syncterm.bbsdev.net, ipingthereforeiam.com, any address, or a file) · `Alt+Q` quick connect ·
`F6` local test pattern · `F4` color theme · `F9` check for updates · `F1` help · `F2` settings · `F10` quit.

## While connected
`Alt+Q` quick connect, `Alt+Z` menu, `Alt+H` hang up, `Alt+U` upload, `Alt+D` download, `Alt+T` new tab,
`Alt+M` BBS mouse on/off, `Alt+V` / `Shift+Ins` / right-click paste, drag to select (copied on release),
`Shift+PgUp/PgDn` or wheel for scrollback, `Alt+Enter` fullscreen.
Select, copy and paste always work: BBS mouse reporting is ignored unless you turn it on.

See USER_GUIDE.md for everything and CHANGELOG.md for what changed.

## Build
```
GOOS=windows GOARCH=amd64 go build -ldflags "-s -w -H windowsgui" -o goterm.exe .
GOOS=linux   GOARCH=amd64 go build -ldflags "-s -w" -o goterm .
GOOS=linux   GOARCH=amd64 go build -tags cli -ldflags "-s -w" -o goterm-cli .
```
Config: `%APPDATA%\GoTerm\config.json` (Windows), `~/.config/GoTerm/config.json` (Linux).

## Licence
RIPscrip support is derived from SyncTERM and is GPL-2.0-or-later; see NOTICE.md. The source is in every release.
