**INFO**: To insert images that change over time:

```renpy
image bg annroom = "location/annroom-[tm.image_time].webp"
```

**INFO**: To block the possibility of spending time:
```renpy
# to lock
$ flags["not_can_spend_time"] = False
# to unlock
$ flags["not_can_spend_time"] = True
```

![image](https://user-images.githubusercontent.com/67595890/178841887-9a556da2-6e3d-4794-b4ff-cddf4cdb6440.png)

## Time Label

( **Recommended** )

### Defalut Value

```renpy
define DEFAULT_WAIT_HOUR = 1
define DEFAULT_HOUR_OF_NEW_DAY = 5
define DEFAULT_BLOCK_SPENDTIME_DIALOGUE = _("You can't do that now")
```

### New Day

```renpy
call new_day
call new_day(time_of_new_day = 9, close = False)
```

### Wait

```renpy
call wait
call wait(wait_hour = 3, close = False)
```

### After spending time
In case of manual time change use this Label as a closure
```renpy
jump after_spending_time
```

## Time Handler

The class that handles Time is [TimeHandler](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/time_handler.rpy#L22).



### get_hour_name

### get_weekday_name

### new_hour

### update_image_time

### new_day

### now_is_between

now_is_between (self, end, start = 0): check if the current time is between start and end.

I have set by default that when you wait you wait for 1 hour, if you want to change for example to manage morning, afternoon, evening and night just change wait_hour to [tool/time_label.rpy](/game/tool/time_label.rpy)

```renpy
define wait_hour = 1
```

I have also inserted a time block, which is unlocked by default: bl_values.get("block_spendtime") (guarda [bl_values]()). If it is active it displays the following text of the variable "block_spendtime_dialogue" which is in [tool/time_label.rpy](/game/tool/time_label.rpy)

```renpy
define block_spendtime_dialogue = _("You can't do that now")
```
