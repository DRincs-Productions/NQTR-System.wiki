***IMPORTANT***: always close labels with: [Methods for closing a label](https://github.com/DRincs-Productions/NQTR-toolkit/wiki/Methods-for-closing-a-label)

Example:

```renpy
label take_product:
    # Costume Code
    call screen room_navigation
```

***INFO***: day_deadline & day_start must be >0, if not the value will be ignored

---

The [Act class](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action.rpy#L2) is a class for create an action.
This class extend ( have all properties and methods of ) Button class, is very important read the [NQTR Button wiki](Button).

## Usage

**INFO**: For don't create problems if you not implement this in your project, the `actions` are not defined by default empty. BUT not save the changes.

For implement this you need to add this in your project:

```renpy
init python:
    from pythonpackages.nqtr.action import Act

# habitual actions
# dictionary that cannot be modified at runtime, only by modifying the code. (content is not based on saves, but from the code)
# Wiki: https://github.com/DRincs-Productions/NQTR-toolkit/wiki/Action#add-an-action-in-dictionary
define df_actions = {
}
```

## Normal Actions (with side button)

![image](https://user-images.githubusercontent.com/67595890/178352676-426ed046-e5be-4b98-8a23-444513d1c19c.png)

### Add an Action in [dictionary](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_value.rpy)

**Recommended**

(**code-snippets**: `DR_ActionAdd_in_dict`)

```renpy
# dictionary editable at runtime, but it is strongly discouraged to pre-enter elements (dictionary contents are based only on saves)
default actions = {}

# habitual actions
# dictionary that cannot be modified at runtime, only by modifying the code. (content is not based on saves, but from the code)
define df_actions = {
    "action_id" : Action(name = _("Name"),  button_icon = "/icon_url.webp", label_name = "label_be_started", room_ids=["room_id_1", "room_id_2"], hour_start=0, hour_stop=24),
}
```

### Add an Action

**Recommended only** if the action is used a few times

(**code-snippets**: `DR_ActionAdd`)

```renpy
actions["action_id"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", label_name = "label_be_started", room_ids=["room_id_1", "room_id_2"], hour_start=0, hour_stop=24)
actions["deleted after 2 days"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", day_deadline=2)
actions["will start after 2 days"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", day_start=3)
```

### Remove an Action

(**code-snippets**: `DR_ActionRemove`)

```renpy
python:
    actions.pop("action_id")
```

## Action wich Picture in background

![image](https://user-images.githubusercontent.com/67595890/178355639-21fe3fb0-1e93-4d61-9c5e-1aa8d227f0a6.png)

These Actions have insert a button at the x,y position.

To create one just value the parameter `picture_in_background` and `xpos`, `ypos`

**Info**: An Action can have both the side button and the x,y button

### Add an Action wich Picture in background

(**code-snippets**: `DR_ActionAdd_inBG`)

```renpy
python:
    actions["action_id"] = Action(name = _("Name"),  picture_in_background = "/icon_url.webp", label_name = "label_be_started", room_ids=["room_id_1", "room_id_2"], hour_start=0, hour_stop=24)
```

### Add an Action wich Picture in background in [dictionary](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_value.rpy)

(**code-snippets**: `DR_ActionAdd_inBG_in_dict`)

```renpy
# dictionary editable at runtime, but it is strongly discouraged to pre-enter elements (dictionary contents are based only on saves)
default actions = {}

# habitual actions
# dictionary that cannot be modified at runtime, only by modifying the code. (content is not based on saves, but from the code)
define df_actions = {
    "action_id" : Action(name = _("Name"),  picture_in_background = "/icon_url.webp", label_name = "label_be_started", room_ids=["room_id_1", "room_id_2"], hour_start=0, hour_stop=24),
}
```
