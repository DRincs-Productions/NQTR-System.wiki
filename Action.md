
**ATTENTION**: for the icon you have to create the idle image: [Special idle Icon](Idle-Icon)

**IMPORTANT**: always close labels with: `call screen room_navigation` ( **[Undergoing Improvement](https://github.com/DRincs-Productions/NQTR-toolkit/issues/16)** )

Example:

```renpy
label take_product:
    # Costume Code
    call screen room_navigation
```

**INFO**: day_deadline & day_start must be >0, if not the value will be ignored

The [Act class](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action.rpy#L2) is the fundamental element.

## Normal Actions (with side button)

![image](https://user-images.githubusercontent.com/67595890/178352676-426ed046-e5be-4b98-8a23-444513d1c19c.png)

### Add an Action in [dictionary](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_value.rpy)

**Recommended**

(**code-snippets**: `DR_ActionAdd_in_dict`)

```renpy
# dictionary editable at runtime, but it is strongly discouraged to pre-enter elements (dictionary contents are based only on saves)
default routine = {}

# habitual routine
# dictionary that cannot be modified at runtime, only by modifying the code. (content is not based on saves, but from the code)
define df_routine = {
        "alice_sleep"       :   Commitment(ch_talkobj_dict={"alice" : TalkObject(label_name="talk_sleep")}, tm_start=20, tm_stop=10, location_id="house", room_id="alice_room", bg="bg alice roomsleep"),
        "alice_lounge"      :   Commitment(tm_start=10, tm_stop=14, location_id="house", room_id="lounge", bg=None),
        "alice_go_school"   :   Commitment(tm_start=10, tm_stop=14, location_id="school", type="no_week", bg=None),
        "alice_read"        :   Commitment(ch_talkobj_dict={"alice" : TalkObject(bg="bg alice terrace talk")}, tm_start=14, tm_stop=20, location_id="house", room_id="terrace", bg="bg alice terrace"),
}
}
```

### Add an Action

**Recommended only** if the action is used a few times

(**code-snippets**: `DR_ActionAdd`)

```renpy
actions["action_id"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", label_name = "label_be_started", rooms=["room_id_1", "room_id_2"], tm_start=0, tm_stop=24)
actions["deleted after 2 days"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", day_deadline=2)
actions["will start after 2 days"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", day_start=3)
```

### Remove an Action

(**code-snippets**: `DR_ActionRemove`)

```renpy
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
actions["action_id"] = Action(name = _("Name"),  picture_in_background = "/icon_url.webp", label_name = "label_be_started", rooms=["room_id_1", "room_id_2"], tm_start=0, tm_stop=24)
```

### Add an Action wich Picture in background in [dictionary](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_value.rpy)

(**code-snippets**: `DR_ActionAdd_inBG_in_dict`)

```renpy
# dictionary editable at runtime, but it is strongly discouraged to pre-enter elements (dictionary contents are based only on saves)
default actions = {}

# habitual actions
# dictionary that cannot be modified at runtime, only by modifying the code. (content is not based on saves, but from the code)
define df_actions = {
    "action_id" : Action(name = _("Name"),  picture_in_background = "/icon_url.webp", label_name = "label_be_started", rooms=["room_id_1", "room_id_2"], tm_start=0, tm_stop=24),
}
```
