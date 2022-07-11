![Action](https://user-images.githubusercontent.com/67595890/178110271-3a5f72ea-b6e9-4c39-9586-02e259d6f937.jpg)

The [Action class](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action.rpy#L2) is the fundamental element.

**Attention**: for the icon you have to create the idle image: [Special idle Icon](Special-idle-Icon)

**Attention**: always close labels with: `call screen room_navigation`

Example:
```renpy
label take_product:
    # Costume Code
    call screen room_navigation
```

## Normal Actions (with side button)

Add an Action:

(**code-snippets**: `DR_ActionAdd`) 

```renpy
$ actions["id_action"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", label_name = "label_be_started", rooms=["room_id_1", "room_id_2"], tm_start=0, tm_stop=24)
$ actions["deleted after 2 days"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", day_deadline=2)
$ actions["will start after 2 days"] = Action(name = _("Name"),  button_icon = "/icon_url.webp", day_start=3)
```

Add an Action in [dictionary](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_value.rpy):

(**code-snippets**: `DR_ActionAdd_in_dict`) 

```renpy
# dictionary editable at runtime, but it is strongly discouraged to pre-enter elements (dictionary contents are based only on saves)
default actions = {}

# habitual actions
# dictionary that cannot be modified at runtime, only by modifying the code. (content is not based on saves, but from the code)
define df_actions = {
    "id_action" : Action(name = _("Name"),  button_icon = "/icon_url.webp", label_name = "label_be_started", rooms=["room_id_1", "room_id_2"], tm_start=0, tm_stop=24),
}
```

Remove an Action:

```renpy
sp_actions.pop('take_product')
```


Remove an Action:




Other parameters (not mandatory) are:

sp_room: it is used only in sp_actions (explained later), and is the place where the action will take place.
IMPORTANT: specify in sp_room the id of the room where the action will take place.

icon_selected: if it is not icon_selected=None then in the icon_selected will be used for selected_idle & selected_hover

tm_start & tm_stop: time when the event can be executed

day_start & day_deadline: day when the event will start. and the day when it will end, if it is in sp_actions it will be deleted

is_in_room & xpos & ypos: if is_in_room=True then the action will not be in the buttons at the side, but is an image with xalign yalign position.






###### Habitual Action

```renpy
define df_actions = {
        "nap"       :   Action(_("Nap"), "/interface/action-sleep.webp", label = "nap", tm_start=5, tm_stop=23), 
        "sleep"     :   Action(_("Sleep"), "/interface/action-alarm.webp", label = "sleep", tm_start=23, tm_stop=5), 
    }
```

Habitual Actions are the actions that are usually performed. as explained before I used define for convenience. so they cannot be removed and added during the execution of the game, but only manually in the code.

###### Special Action

```renpy
default sp_actions = {}
```

The Special Actions are the actions that are not usual. I used default, so they can be removed and added during the execution of the game.
IMPORTANT: specify in sp_room the id of the room where the action will take place
