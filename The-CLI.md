## ⌨️ Not really, tho
![image](https://github.com/rvcalisto/mxiv/assets/16952101/bd16d77c-11b8-4ba9-b00f-621d0d29bb19)

MXIV's CLI isn't the traditional command line interface running on a console emulator, but more of a special - and hopefully somewhat conductive - menu of actions, methods and options that can be triggered or accelerated by the user.

Every feature is provided by an action listed there, with a description and hints for inner methods and some options when applicable. Depending on the current tab type, different actions will be present, as different components have a different set of actions.

By default, the CLI is accelerated by the **x** key.

<br>

## 👇 Performing actions

Let's say you want to open both ```Images``` and ```Videos``` user directories in the current tab. To do so you would enter: 
- ```open ~/Images ~/Videos``` in the CLI, or
- ```open "~/My Images" "~/My Videos"``` for paths with white-spaces.

<br>

## ⚡ Accelerating an action

Accelerating an action is done by specifying:

- ```accel``` ```set``` ```<component>``` ```key/combo``` ```<action...>```

> Accelerators set for the ```base``` component are available on every other component, but will be overruled if said other component also has an action accelerated by the same key/combo.

<br>

For example, to accelerate the action ```open ~/Music``` with the keys ```shift``` and ```m```:
- ```accel set viewer shift+m open ~/Music``` or
- ```accel set viewer shift+m default``` to revert this accelerator to its default state.

<br>

Default accelerators can also be masked or overwritten:
- ```accel set base g mask``` : pressing ```g``` will no longer open a ```library``` tab
- ```accel set base n tab new``` : pressing ```n``` will open a new tab instead of window

<br>