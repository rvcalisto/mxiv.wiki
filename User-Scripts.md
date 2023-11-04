It's possible to extend MXIV with your own user scripts by using ```Viewer```'s component action: ```runScript```.

```runScript``` runs a user given command on the native shell and optionally displays an in-app notification. 
- Additionally, it also replaces ```%F``` and ```%N``` with the currently displayed media file ```filepath``` and ```basename```, respectively.

<br>

## ✏️ Examples

To open the calculator on Windows and notify the user:
- ```runScript calc "opened the Windows calculator"```

To open the current video file with a better video player on Linux:
- ```runScript "mpv %F"```

To run a python script with the current file ```filepath``` as first argument:
- ```runScript "python path/to/myPyScript.py %F"```

To open the current file in KDE Plasma's file explorer, Dolphin, on Linux:
- ```runScript "dolphin --select %F"```

To copy the current file to the clipboard as a .png, then notify the user, on Linux:
- ```runScript "xclip -selection clipboard -target image/png %F" "copied to clipboard (as png)"```

<br>

## 🚀 Accelerating user scripts

Like other actions, userScripts can also be keyboard accelerated by prefixing ```accel set <component> ...``` to it. 

Copy current file to clipboard as a .png on ```control + c```:
- ```accel set viewer control+c runScript "xclip -selection clipboard -target image/png %F" "copied to clipboard (as png)"```

Open current file with gimp on ```shift + e```, display in-app notification:
- ```accel set viewer shift+c runScript "gimp %F" "edit on gimp"```, or
- ```accel set viewer shift+c default``` to revert this accelerator.

<br>