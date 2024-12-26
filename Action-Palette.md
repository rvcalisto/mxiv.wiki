![image](https://github.com/user-attachments/assets/4397b014-516b-4dbd-a1fe-d6529d559eb8)

The Action Palette lists all methods that can be triggered or accelerated by the user in the current context. Each action provides its own description and options when applicable. Depending on the current tab, actions may vary as different tab types may implement different actions.
  
By default, the Action Palette is accelerated by the `x` key.

<br>

## Performing actions

To open both `~/Images` and `~/Videos` directories in the default tab: 
- `open ~/Images ~/Videos` in the action palette, or
- `open "~/My Images" "~/My Videos"` for paths with white-spaces.

<br>

## Accelerating an action

Accelerating an action is done by specifying:

- `accel` `set` `<component>` `key/combo` `<action...>`

> Accelerators set for the `base` component are available on any tab type, but will be overruled if said tab type also has an action accelerated by the same key/combo.

<br>

For example, to accelerate `open ~/Music` with `shift` + `m`:
- `accel set viewer shift+m open ~/Music` or
- `accel set viewer shift+m default` to revert this accelerator to its default state.

<br>

Default accelerators can also be masked or overwritten:
- `accel set base g mask` : pressing `g` will no longer open a `library` tab
- `accel set base n tab new` : pressing `n` will open a new tab instead of window

<br>
