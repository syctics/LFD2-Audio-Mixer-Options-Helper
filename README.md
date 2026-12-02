YOU NEED PYTHON 3 FOR WINDOWS 

1. Left 4 Dead 2 on Steam (Windows).
2. Python 3 for Windows (free): https://www.python.org/downloads/
   When installing, tick "Add python.exe to PATH".
   If "Start Audio Mixer.bat" says 'py' is not recognized, see
   "If py does not work.txt" in this folder.
3. The Workshop add-on: click Subscribe on the Workshop page.
4. This AudioMixerHelper folder (from the download link on the Workshop page).


STEP BY STEP
------------
1. Subscribe to the Audio Mixer on the Steam Workshop. Start L4D2 once and check
   that Add-ons (main menu) lists "Audio Mixer" with a tick. Close the game.

2. Unzip the helper anywhere you like, for example  Documents\AudioMixerHelper .
   It finds your L4D2 folder through Steam by itself. (If it can't, open
   config.json and add your game folder, e.g.
   {"port": 29117, "password": "...", "game_folder": "D:\\SteamLibrary\\steamapps\\common\\Left 4 Dead 2"}
   using double backslashes.)

3. Pick your own password (letters and numbers only, e.g. mix4829ab). Replace
   CHANGEME with it in BOTH of these files, opened with Notepad:
      config.json      ->  {"port": 29117, "password": "YOURPASSWORD"}
      Play L4D2.bat    ->  the line  set "PASSWORD=CHANGEME"
   It is only used on your own PC between the helper and the game.

4. Choose how the helper starts:

   A) AUTOMATIC (recommended): the helper starts hidden with the game and closes
      with it. In Steam: right-click Left 4 Dead 2 > Properties > Launch Options.
      Clear the box and paste the full path to Play L4D2.bat in quotes, then
      %command% , for example:
         "C:\Users\YOURNAME\Documents\AudioMixerHelper\Play L4D2.bat" %command%
      Tip: Shift + right-click Play L4D2.bat > "Copy as path" gives you the
      quoted path.
      Your own launch options (like -novid) now go in Play L4D2.bat on the
      set "MY_OPTIONS="  line. Step by step: "How to add launch options.txt".

   B) MANUAL: you start the helper yourself when you want to change levels.
      In Steam's Launch Options box put:
         -netconport 29117 -netconpassword YOURPASSWORD
      plus any of your own options after it. Then, when you want to change
      levels, double-click "Start Audio Mixer.bat" and leave its window open
      while you set the sliders.

5. Press Play in Steam.


HOW TO USE
----------
- Main menu > Options > Audio Mixer. Drag a slider: 0% = muted, 100% = normal,
  200% = twice as loud. Each change plays a sample sound so you hear the level.
- Changes apply at the main menu. Set them before you join a game.
- DONE keeps your changes, CANCEL puts the sliders back.
- Your levels are saved and stay applied every time you play, even when the
  helper isn't running. Only move sliders while the helper is running: when it
  connects, it puts the sliders back to your saved levels.


GOOD TO KNOW
------------
- The sliders store their values in unused controller sensitivity settings. If
  you play L4D2 with a gamepad, the mod can change your stick settings.
  To put them back: in a command window inside this folder, run
       py audio_mixer_helper.py --restore
  (with the game running and started with the -netconport settings).
- The helper writes  left4dead2\addons\audiomixer.vpk  (your levels) and turns
  it on in left4dead2\addonlist.txt. It backs up addonlist.txt first.
- Other mods that change the same menus (Options list, pause menu, Audio/Video
  screen) can clash with this one. HUD mods that only change the in-game HUD
  are fine.
- Menu text is English only.
- If something doesn't work, look in helper_log.txt in this folder.


UNINSTALL
---------
1. Gamepad users: run the --restore command above first.
2. Unsubscribe on the Workshop.
3. Delete this folder and  left4dead2\addons\audiomixer.vpk .
4. Clear Steam's Launch Options (or put your old ones back).
1. Left 4 Dead 2 on Steam (Windows).
2. Python 3 for Windows (free): https://www.python.org/downloads/
   When installing, tick "Add python.exe to PATH".
   If "Start Audio Mixer.bat" says 'py' is not recognized, see
   "If py does not work.txt" in this folder.
3. The Workshop add-on: click Subscribe on the Workshop page.
4. This AudioMixerHelper folder (from the download link on the Workshop page).


STEP BY STEP
------------
1. Subscribe to the Audio Mixer on the Steam Workshop. Start L4D2 once and check
   that Add-ons (main menu) lists "Audio Mixer" with a tick. Close the game.

2. Unzip the helper anywhere you like, for example  Documents\AudioMixerHelper .
   It finds your L4D2 folder through Steam by itself. (If it can't, open
   config.json and add your game folder, e.g.
   {"port": 29117, "password": "...", "game_folder": "D:\\SteamLibrary\\steamapps\\common\\Left 4 Dead 2"}
   using double backslashes.)

3. Pick your own password (letters and numbers only, e.g. mix4829ab). Replace
   CHANGEME with it in BOTH of these files, opened with Notepad:
      config.json      ->  {"port": 29117, "password": "YOURPASSWORD"}
      Play L4D2.bat    ->  the line  set "PASSWORD=CHANGEME"
   It is only used on your own PC between the helper and the game.

4. Choose how the helper starts:

   A) AUTOMATIC (recommended): the helper starts hidden with the game and closes
      with it. In Steam: right-click Left 4 Dead 2 > Properties > Launch Options.
      Clear the box and paste the full path to Play L4D2.bat in quotes, then
      %command% , for example:
         "C:\Users\YOURNAME\Documents\AudioMixerHelper\Play L4D2.bat" %command%
      Tip: Shift + right-click Play L4D2.bat > "Copy as path" gives you the
      quoted path.
      Your own launch options (like -novid) now go in Play L4D2.bat on the
      set "MY_OPTIONS="  line. Step by step: "How to add launch options.txt".

   B) MANUAL: you start the helper yourself when you want to change levels.
      In Steam's Launch Options box put:
         -netconport 29117 -netconpassword YOURPASSWORD
      plus any of your own options after it. Then, when you want to change
      levels, double-click "Start Audio Mixer.bat" and leave its window open
      while you set the sliders.

5. Press Play in Steam.


HOW TO USE
----------
- Main menu > Options > Audio Mixer. Drag a slider: 0% = muted, 100% = normal,
  200% = twice as loud. Each change plays a sample sound so you hear the level.
- Changes apply at the main menu. Set them before you join a game.
- DONE keeps your changes, CANCEL puts the sliders back.
- Your levels are saved and stay applied every time you play, even when the
  helper isn't running. Only move sliders while the helper is running: when it
  connects, it puts the sliders back to your saved levels.


GOOD TO KNOW
------------
- The sliders store their values in unused controller sensitivity settings. If
  you play L4D2 with a gamepad, the mod can change your stick settings.
  To put them back: in a command window inside this folder, run
       py audio_mixer_helper.py --restore
  (with the game running and started with the -netconport settings).
- The helper writes  left4dead2\addons\audiomixer.vpk  (your levels) and turns
  it on in left4dead2\addonlist.txt. It backs up addonlist.txt first.
- Other mods that change the same menus (Options list, pause menu, Audio/Video
  screen) can clash with this one. HUD mods that only change the in-game HUD
  are fine.
- Menu text is English only.
- If something doesn't work, look in helper_log.txt in this folder.


UNINSTALL
---------
1. Gamepad users: run the --restore command above first.
2. Unsubscribe on the Workshop.
3. Delete this folder and  left4dead2\addons\audiomixer.vpk .
4. Clear Steam's Launch Options (or put your old ones back).
