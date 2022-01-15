# Repair Mods / Client-side

<b>For players:</b>

![mod-mismatch-example](https://i.ibb.co/4MrjnP1/mismatchexample-S.png)

Using a simple script I have created, you can now fix mismatching mods in seconds. No more fumbling around the filesystem in frustration searching for what mod ID is failing.

Mod mismatches occur for _several reasons_, the most common being the server you are trying to join has the latest version of a mod and your client hasn't fetched that update from the Workshop yet OR vice-versa. 

There are several documented methods which claim that mismatches can be fixed by doing XYZ- This script does all of that with minimal input and doesn't make you restart Steam, re-download or verify unnecessary files.

Types of connection errors include but are not limited to: Mismatch, file/ mod not found on client/ server, Workshop item is different than what is on server, etc.

### Installation
Unzip `Project Zomboid - Repair Client Mods.bat` from the archive into your <b>"\Steam\"</b> directory and run the `.bat`. Repair logs are stored in <b>"\Steam\logs\pz_*.txt"</b>.

<br>

ONLY SUPPORTS MISMATCHING MODS CURRENTLY

PLEASE SUPPLY YOUR VARIOUS FAILED TO CONNECT ERRORS SO I MAY ADD MORE FUNCTIONALITY TO THIS TOOLSET

#





<br>

# Repair PZ Mods / Server-side

WIP SECTION

For hosts:


<br>

# Expanded Dedicated Server Hosting

WIP SECTION

For hosts:

• Backup saves on server boot & shutdown

• Option to restart server after the quit command

• Force Steam_appID on launch - (If the server is ran from the Steam library, the incorrect app ID is inserted)

• CMD window now has a title: "Project Zomboid Dedicated Server" - (Previously "CMD.exe")

• Schedule custom messages and restarts - (WIP, not included currently)

Dedicated servers typically grab updates each time they are launched. They also cannot update while they're live, much like the game itself cannot update while it is running. Servers should restart at regular intervals to avoid mismatches.
