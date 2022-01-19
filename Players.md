# Fetch Logs
Can be ran from anywhere, opens the <b>"C:\Users\\%username%\Zomboid\Logs"</b> directory, and https://filebin.net/. Displays the filenames for the most recent logs. Particularly useful for those who aren't sure where their logs are located, or users wanting a quicker way to access them.

#

Unzip `Project Zomboid - Fetch Logs.bat` from the archive anywhere on your system and run the `.bat`.

<br>

# Repair Mods

![mod-mismatch-example](https://i.ibb.co/4MrjnP1/mismatchexample-S.png)

Fix mismatching mods in seconds. No more fumbling around the filesystem in frustration searching for what mod ID is failing.

Mod mismatches occur for _several reasons_, the most common being the server you are trying to join has the latest version of a mod and your client hasn't fetched that update from the Workshop yet OR vice-versa. 

There are a ton of documented methods which claim that mismatches can be fixed by doing XYZ- This script does all of that with minimal input and doesn't make you restart Steam, re-download or verify unnecessary files.

#

Unzip `Project Zomboid - Repair Client Mods.bat` from the archive into your <b>"\Steam\"</b> directory and run the `.bat`. Repair logs are stored in <b>"\Steam\logs\pz_*.txt"</b>.

If the mod doesn't generate a "Fail ID" inside the Debug logs, this script will not automatically detect it as a failing mod. It is currently impossible to detect errors such as "file not found", as it appears only generalized logs are created.

Types of connection errors include but are not limited to: Mismatch, file/ mod not found on client/ server, Workshop item is different than what is on server, etc.

However, you could also completely remove a mod that is causing you issues by manually entering the mod ID.

<br>

