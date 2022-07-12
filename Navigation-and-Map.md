**INFO**: Navigation is based on defined dictionaries

![Navigation](https://user-images.githubusercontent.com/67595890/178109985-6244ffe0-a7d6-426e-a26b-ac93ad8a300a.jpg)

## Room

The [Room class](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/nav_class.rpy#L9) is the fundamental element.


### Add an Room in [dictionary](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/nav_value.rpy):

(**code-snippets**: `DR_RoomAdd_in_dict`) 

```renpy
# dictionary editable at runtime, but it is strongly discouraged to pre-enter elements (dictionary contents are based only on saves)
default actions = {}

# habitual actions
# dictionary that cannot be modified at runtime, only by modifying the code. (content is not based on saves, but from the code)
define df_actions = {
    "id_action" : Action(name = _("Name"),  button_icon = "/icon_url.webp", label_name = "label_be_started", rooms=["room_id_1", "room_id_2"], tm_start=0, tm_stop=24),
}
```

```renpy
define rooms = [
        Room(id="my_room", id_location="house", name=_("MC room"), icon="icon myroom", bg="bg myroom", id_actions = ["sleep","nap",]), 
        Room(id="bathroom", id_location="house", name=_("Bathroom"), icon="icon bathroom", bg="bg bathroom"), 
        Room(id="lounge", id_location="house", name=_("Lounge"), icon="icon lounge", bg="bg lounge"), 
        Room(id="terrace", id_location="house", name=_("Terrace"), icon="icon terrace", bg="bg terrace"), 
    ]
```

ATTENTION: for the icon you have to create the idle image with a name of your choice ("icon myroom"), and for selected_idle & selected_hover with the previous name + " a" ("icon myroom a"). if you want to modify this condition you have to change it in [tool/screens.rpy](/game/tool/screens.rpy).
I recommend the following way:

```renpy
image icon myroom = "location/myroom-icon.webp"

image icon myroom a = im.MatrixColor("location/myroom-icon.webp", im.matrix.brightness(-0.5))
```

To select the room the player will be in at the beginning:

```renpy
label start:
    $ cur_room = rooms[0]
    $ cur_location = locations[cur_room.id_location]
```

### Closed Room

It is possible to make a room closed: ... is a dictionary of closed rooms (id=room_id : Commitment()), it is used in change_room and in after_wait closed rooms are deleted (every hour). the expiration time is .tm_stop, if you don't want a deadline: .tm_stop = None.
The room will remain closed from tm_start to tm_stop, only if at least one NPC is present in it, if you want the room always closed: .chs = None.

Examples of how to add them:

```renpy
$ closed_rooms[cur_room.id] = df_routine["alice_sleep"]
jump after_wait
```

```renpy
$ closed_rooms[cur_room.id] = df_routine["alice_sleep"]
# does not expire
$ closed_rooms[cur_room.id].tm_stop = None
# will remain closed even if there are no NPCs inside.
$ closed_rooms[cur_room.id].chs = None
jump after_wait
```

```renpy
$ closed_rooms[cur_room.id] = Commitment(chs={"alice" : None}, tm_start=14, tm_stop=20)
jump after_wait
```

Where to change the image of the closed door or customise the event? in closed_room_event.

## Location

In the Location() class it is mandatory to define id , key_map & id_externalroom (id of the room which will be opened when moving from one location to another across the map).

xalign yalign is for defining the position of the icon on the map.

```renpy
define locations = {
        "house"     :   Location(id = "house", key_map="map", id_externalroom="terrace", name=_("MC house"), icon="icon map home", xalign=0.3, yalign=0.2), 
    }
```

## Map

![Map](https://user-images.githubusercontent.com/67595890/178110045-34cd7b96-5010-48bb-89a0-5598d5848fb0.jpg)

I preferred not to create a map class. the reason why I preferred to create a list of maps is to give the possibility to create more maps to travel in.

```renpy
define map_images = {
        "map"       :   "bg map",
    }
```

Please note that to check whether the map can be used I used check_goout in open_map:

```renpy
define block_goout_dialogue = _("Now is not the time to go outside")
label check_goout:
    if(bl_values.get("goout") == False):
        "[block_goout_dialogue]"
        call screen room_navigation
    return
```

Unlock the map:

```renpy
bl_values["goout"] = True
```
