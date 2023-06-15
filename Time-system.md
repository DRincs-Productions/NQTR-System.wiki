***INFO***: To insert images that change over time:

```renpy
image bg annroom = "location/annroom-[tm.timeslot_number].webp"
```

***INFO***: To block the possibility of spending time:

```renpy
# to lock
$ set_flags("not_can_spend_time", False)
# to unlock
$ set_flags("not_can_spend_time", True)
```

---

![image](https://user-images.githubusercontent.com/67595890/178841887-9a556da2-6e3d-4794-b4ff-cddf4cdb6440.png)

You can manage time through 
* [Renpy labels: Time Label](#Time-Label) ( **Recommended** )
* [Class functions: Time Handler](#Time-Handler)

## Time Label

### Defalut Value

```renpy
# pressing the hold button will increase the time of:
define DEFAULT_WAIT_HOUR = 1
# using the default new day function the time of the next day will be:
define DEFAULT_HOUR_OF_NEW_DAY = 5
define DEFAULT_BLOCK_SPENDTIME_DIALOGUE = _("You can't do that now")
```

### New Day

(**code-snippets**: `DR_NewDay`)

```renpy
call new_day
call new_day(time_of_new_day = 9)
```

### Wait

(**code-snippets**: `DR_Wait`)

```renpy
call wait
call wait(wait_hour = 3)
```

## Time Handler

The class that handles Time is [TimeHandler](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/time_handler.rpy#L22).
The class has already been instantiated is to be preset [here](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/time_handler.rpy#L136)

### Now is between

(**code-snippets**: `DR_NowIsBetween`)

Check if the current time is between start and end

```renpy
if (now_is_between(start=routine.hour_start, end=routine.hour_stop)):
    # ...
```

### New Day manualy

Procedure **not recommended**, use appropriate [label](#Time-Label).

**Tip**: use [**after_spending_time**](Methods-for-closing-a-label#jump-after_spending_time) at the end

```renpy
$ new_day()
```

### New Houre manualy

Procedure **not recommended**, use appropriate [label](#Time-Label).

**Tip**: use [**after_spending_time**](Methods-for-closing-a-label#jump-after_spending_time) at the end.

```renpy
$ new_hour(3)
```
