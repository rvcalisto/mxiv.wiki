![image](https://github.com/user-attachments/assets/98c4444a-09eb-4177-bbbe-0a90a8c0d6d0)

It's possible to extend MXIV with your own user scripts by using the base `runScript` action. It is done by specifying:
- `runScript` `<script>` `[message]`

The command will then execute the given script expression or file in the native shell, where:
- `%F` and `%N` symbols in `<script>` are replaced with the currently displayed media `filepath` and `basename`, respectively.
- `[message]` will be shown as an in-app notification if provided.

<br>

## Examples

Open the calculator on Windows and notify the user:
- `runScript calc "opened the Windows calculator"`

Open the current video file on a better video player on Linux:
- `runScript "mpv %F"`

Run a python script with the current file `filepath` as its first argument:
- `runScript "python path/to/myPyScript.py %F"`

Open the current file in KDE Plasma's file explorer, Dolphin, on Linux:
- `runScript "dolphin --select %F"`

Copy the current file to the clipboard as a .png, then notify the user, on Linux:
- `runScript "xclip -selection clipboard -target image/png %F" "copied to clipboard (as png)"`

<br>

## Accelerating user scripts

Like any other action, `runScript` can also be keyboard accelerated by prefixing `accel set <component> ...` to it. 

### Examples

Copy current file to clipboard as a .png by running a script on `control` + `c`:
- `accel set viewer control+c runScript "~/Scripts/copy2Clipboard.sh %F"`

Open current file with gimp on `shift` + `e`, display in-app notification:
- `accel set viewer shift+c runScript "gimp %F" "edit on gimp"`, or
- `accel set viewer shift+c default` to revert this accelerator.

<br>
