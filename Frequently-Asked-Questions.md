**Q**: How do I just play the game with others?

**A**: Just set up your client and join one of the community servers available.
***
**Q**: An error box shows up that I can't read

**A**: Go to the box, press Ctrl+C, go to Google Translate, paste.
***
**Q**: The server launcher closes instantly, I don't know what the issue is

**A**: Open Run Erupe.bat in notepad, add a new line and just write 'pause'. Save and run, continue to diagnose the issue from here.
***
**Q**: mhf.exe is not in my client directory

**A**: Windows Defender deleted it because GameGuard AntiCheat was removed from the executable. You need to exclude Windows Defender from scanning the folder where your client files are.
***
**Q**: I get the error SIGN_EPASS

**A**: Either your password is incorrect or you changed your password in the database to be unencrypted. You'll have to re-encrypt it with [this link](https://bcrypt-generator.com/).
***
**Q**: I get the error SIGN_UNKNOWN

**A**: This is short for 'Server is Unknown' and means you have a network issue. There are a lot of steps in setting up your network connection to connect properly, ensure your hosts files and all IPs in config.json are set correctly before asking for further help.
***
**Q**: The game says Server Full

**A**: First, double check the server you are connecting to has a maximum player count more than 0. Otherwise you have set the IPs in config.json incorrectly or one of the entries in your hosts file.
***
**Q**: Error 10054

**A**: Your server crashed. Usually this is because you do not have a 'savedata' folder within your Erupe folder.
***
**Q**: 'The webpage cannot be found' displays in the launcher

**A**: Delete your Internet Explorer cache. Open the Start Menu, search 'Internet Options', go to General > Delete..., select all the boxes, click Delete.


