| 2015        | Support    | 2017        | Support    | 2019        | Support    |  
| ----------- | ---------- | ----------- | ---------- | ----------- | ---------- |
| 14.00.23026 |            | 14.10.25017 |            | 14.20.27508 | winetricks |
| 14.00.23506 |            | 14.11.25503 | Success    | 14.21.27702 | winetricks |
| 14.00.23918 |            | 14.12.25827 | Success    | 14.22.27905 | winetricks |
| 14.00.24245 | Success    | 14.13.26128 | Success    | 14.23.28105 | winetricks |
|             |            | 14.14.26428 | winetricks | 14.24.28314 | winetricks |
|             |            | 14.15.26726 | winetricks | 14.25.28610 | Failed     |
|             |            | 14.16.27023 | winetricks | 14.26.28801 | Failed     |
|             |            |             |            | 14.27.29110 | Failed     |

# macOS
1. Install XQuartz
   * brew cask install XQuartz
      * https://www.xquartz.org/releases/index.html
2. Install Wine-Staging
   * brew tap homebrew/cask-versions
   * brew cask install wine-staging
      * https://dl.winehq.org/wine-builds/macosx/download.html
      * nano .profile
      * export PATH="/Applications/Wine Staging.app/Contents/Resources/wine/bin:$PATH"
3. Install winetricks
   * brew install winetricks
   * WINE=wine64 winetricks vcrun2015
4. Install Visual C++ 2019 + Windows SDK 10
   * https://drive.google.com/file/d/1CwP6Q-KXbEofCwA2h3MD3G9WzXV5hjtP