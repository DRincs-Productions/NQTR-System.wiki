# Time ( **in progress** )

The class that handles Time is TimeHandler, and if you don't want defaust values you have to change "default tm = TimeHandler()" in [tool/time_handler.rpy](/game/tool/time_handler.rpy). Which has 4 non-obligatory parameters:

hour_new_day: This is the time that is set using the ".new_day ()" function. The ".new_day()" function in addition to passing the changeover to a new day, checks for morning events and checks for "expired" items.

hour & day: the hour and day set at the start of the game.

weekend_day: a value for the weekend day (in process)

has some very important functions, but I suggest managing everything (where possible) with [#Time-Label] (# Time-Label)

Some very intuitive functions:

```renpy
def get_day_number(self):
    #...
def get_weekday_number(self):
    #...
def get_weekday_name(self):
    #...
def new_hour(self, amt=event_duration):
    #...
def new_day(self):
    #...
```

get_hour_name (self): Returns the name of the current timeframe contained in "hour_names". e.g. morning, afternoon ...
To insert images that change over time:

```renpy
image bg annroom = "location/annroom-[tm.image_time].webp"
```

now_is_between (self, end, start = 0): check if the current time is between start and end.

I have set by default that when you wait you wait for 1 hour, if you want to change for example to manage morning, afternoon, evening and night just change wait_hour to [tool/time_label.rpy](/game/tool/time_label.rpy)

```renpy
define wait_hour = 1
```

I have also inserted a time block, which is unlocked by default: bl_values.get("block_spendtime") (guarda [bl_values]()). If it is active it displays the following text of the variable "block_spendtime_dialogue" which is in [tool/time_label.rpy](/game/tool/time_label.rpy)

```renpy
define block_spendtime_dialogue = _("You can't do that now")
```

###### Time Label

To manage time I recommend using the label in [tool/time_label.rpy](/game/tool/time_label.rpy), or the Shares you find in [tool/action_label.rpy](/game/tool/action_label.rpy)

```renpy
label new_day:
    #...

label wait:
    #...

label after_wait:
    # Used after an event or a wait, it updates valid values and makes various checks to know if there are any events in the current time
```

The following advice to customize to your liking:

```renpy
label wait_onehour:
    #...

label nap:
    #...

label sleep:
    #...
```
