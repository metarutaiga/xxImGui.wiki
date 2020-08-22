| Version     | Support    |
| ----------- | ---------- |
| 14.00.24245 | Success    |
| 14.11.25503 | Success    |
| 14.12.25827 | Success    |
| 14.13.26128 | Success    |
| 14.14.26428 | winetricks |
| 14.15.26726 | winetricks |
| 14.16.27023 | winetricks |

# macOS
1. Install XQuartz
* https://www.xquartz.org/releases/index.html
2. Install Wine-Staging
* https://dl.winehq.org/wine-builds/macosx/download.html
* nano .profile
* export PATH="/Applications/Wine Staging.app/Contents/Resources/wine/bin:$PATH"
3. Install winetricks
* brew install winetricks
* WINE=wine64 winetricks vcrun2015
