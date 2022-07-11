### Action

![Action](https://user-images.githubusercontent.com/67595890/178110271-3a5f72ea-b6e9-4c39-9586-02e259d6f937.jpg)

The [Action()](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action.rpy#L2) class is the fundamental element. It is mandatory to define name, icon and label, the unlima is the name of the label that will be called once the button is pressed.

Label example:

```renpy
label order_product:
    # Costume Code
    # Important: must always end with "call screen room_navigation"
    call screen room_navigation
```

Other parameters (not mandatory) are:

sp_room: it is used only in sp_actions (explained later), and is the place where the action will take place.
IMPORTANT: specify in sp_room the id of the room where the action will take place.

icon_selected: if it is not icon_selected=None then in the icon_selected will be used for selected_idle & selected_hover

tm_start & tm_stop: time when the event can be executed

day_start & day_deadline: day when the event will start. and the day when it will end, if it is in sp_actions it will be deleted

is_in_room & xpos & ypos: if is_in_room=True then the action will not be in the buttons at the side, but is an image with xalign yalign position.

Attention: for the icon you have to create the idle image with a name of your choice ("icon myroom"), and for selected_idle & selected_hover with the previous name + " a" ("icon myroom"). if you want to change this condition you have to change it in screens. I recommend the following way:

```renpy
image icon myroom = "location/myroom-icon.webp"

image icon myroom a = im.MatrixColor("location/myroom-icon.webp", im.matrix.brightness(-0.5))
```

Add an Action:

```renpy
sp_actions["order_product"] = Action(_("Order product"), "/interface/action-pc.webp", label = "order_product", sp_room='my_room')
```

Remove an Action:

```renpy
sp_actions.pop('take_product')
```

Remove an Action:

```renpy
label take_product:
    # Costume Code
    $ sp_actions.pop('take_product')
    call screen room_navigation
```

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
