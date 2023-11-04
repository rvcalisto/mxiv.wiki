There are some components in MXIV, but the main ones are the ones that directly interface with the user as tab frames. Tab frame components are types of tabs MXIV can have, each having a purpose and a set of actions that can be discovered, invoked and accelerated through the [CLI](The-CLI).

<br>

## ⚙️ Base (Window, Index)
![image](https://github.com/rvcalisto/mxiv/assets/16952101/5cf392da-0dd8-444e-bcb5-fdb0a6602334)

The Base component is not a frame, but the Index of the application. It manages tabs, provides the CLI and handles key events.

Actions and accelerators for Base are available on every component, but can be overruled if that component implements an action under the same name or has accelerators with the same key/combo.

<br>

## 🎬 Viewer
![image](https://github.com/rvcalisto/mxiv/assets/16952101/d8a5e0fc-d065-4e6d-ac86-bd4f302935f2)

The Viewer frame component presents a File Explorer and a View. It allows you to navigate through your filesystem directories, listing supported media files on the left and displaying them on the right.

It also provides actions for opening files, directories, changing the view factor, zoom, volume, etc.

<br>

## 📚 Library
![image](https://github.com/rvcalisto/mxiv/assets/16952101/49ccb35f-062f-43c6-ba85-63a8528d95df)

The Library frame component keeps a collection of directories and archives <sup>(with 7z)</sup>  that contain supported media files within. It serves as a way to quickly access, search and open galleries often accessed.

<br>