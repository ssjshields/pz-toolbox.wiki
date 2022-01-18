# Repair Mods

![mod-mismatch-example](https://i.ibb.co/4MrjnP1/mismatchexample-S.png)

Using a simple script I have created, you can now fix mismatching mods in seconds. No more fumbling around the filesystem in frustration searching for what mod ID is failing.

Mod mismatches occur for _several reasons_, the most common being the server you are trying to join has the latest version of a mod and your client hasn't fetched that update from the Workshop yet OR vice-versa. 

There are several documented methods which claim that mismatches can be fixed by doing XYZ- This script does all of that with minimal input and doesn't make you restart Steam, re-download or verify unnecessary files.

Types of connection errors include but are not limited to: Mismatch, file/ mod not found on client/ server, Workshop item is different than what is on server, etc.

#

Unzip `Project Zomboid - Repair Client Mods.bat` from the archive into your <b>"\Steam\"</b> directory and run the `.bat`. Repair logs are stored in <b>"\Steam\logs\pz_*.txt"</b>.

<br>

If your mod doesn't generate a Fail ID inside the Debug logs, this script will not automatically detect it as a failing mod. It is currently impossible for me to hook into errors such as "file not found", as they don't actually generate anything in those logs.

However, you could also completely remove a mod that is causing you issues by manually entering the mod ID.

<br>

# Fetch Logs
This is a simple script I created that can be ran from anywhere that opens the <b>"C:\Users\%username%\Zomboid\Logs"</b> directory. It's useful for those who aren't sure where their logs are located, or those wanting a quicker way to access them.

## Installation
Unzip `Project Zomboid - Fetch Logs.bat` from the archive anywhere on your system and run the `.bat`.
