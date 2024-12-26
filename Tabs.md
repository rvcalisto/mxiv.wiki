![image](https://github.com/user-attachments/assets/44a1e2b3-1a42-4312-9846-007c48dd7a6c)

Tabs are the main components of MXIV. Directly interfacing with the user, each tab type provides a purpose and a set of actions that can be discovered, invoked and accelerated through the [`Action Palette`](Action-Palette). 

At their `base` there is a set of shared actions `inherited by all types`. These common actions can be overruled if said tab type has its own implementation or an accelerator conflict.

<br>

## Viewer
![image](https://github.com/user-attachments/assets/358e8051-0da4-40e5-abfc-df82acce2654)

The `Viewer` tab has a `File Explorer` and a `View` component, allowing you to navigate through filesystem directories, list or filter supported media files and display them directly. It provides actions for opening files, directories, and interacting with media presentation like view-factor, zoom, volume, etc.

<br>

## Library
![image](https://github.com/user-attachments/assets/04acb05b-ad23-4955-b137-a914d2d6b057)

The `Library` tab keeps a collection of `directories` and `archives` <sup>_(provided 7z is available)_</sup> containing supported media files within. It serves as a quick way to aggregate, find and navigate through often accessed galleries.

<br>
