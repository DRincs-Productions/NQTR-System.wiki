***INFO***: To insert images that change over time:

```renpy
image bg annroom = "location/annroom-[tm.timeslot_number].webp"
```

## Usage

**INFO**: For don't create problems if you not implement this in your project, the `tm` are not defined by default empty. BUT not save the changes.

For implement this you need to add this in your project:

```renpy
define timeslot_names = [
    (2, _("Night")),
    (8, _("Morning")),
    (14, _("Afternoon")),
    (20, _("Evening")),
]
define weekday_names = [
    _("{#weekday}Monday"),
    _("{#weekday}Tuesday"),
    _("{#weekday}Wednesday"),
    _("{#weekday}Thursday"),
    _("{#weekday}Friday"),
    _("{#weekday}Saturday"),
    _("{#weekday}Sunday")
]
# ATTENTION here it is initialized
# when a save is loaded it is created with the updateTimeHandler() function
default tm = TimeHandler(
    hour_of_new_day = 5,
    hour = 8,
    weekday_weekend_begins = 6,
    day = 0,
    timeslot_names = timeslot_names,
    weekday_names = weekday_names
)
```

## Block the spending time

For block the spending time you can use the flag `not_can_spend_time`:

You need to add the flag in the list of flags:

```renpy
# https://github.com/DRincs-Productions/renpy-utility-lib/wiki/Flags
define flag_keys = [
    # Block all spend_time
    "not_can_spend_time",
]
```

For example:

```renpy
# to lock
$ set_flags("not_can_spend_time", False)
# to unlock
$ set_flags("not_can_spend_time", True)
```

---

![image](https://user-images.githubusercontent.com/67595890/178841887-9a556da2-6e3d-4794-b4ff-cddf4cdb6440.png)

You can manage time through

* [Renpy labels: Time Label](#time-label) ( **Recommended** )
* [Class functions: Time Handler](#time-handler)

## Time Label

### Defalut Value

```renpy
# pressing the hold button will increase the time of:
define DEFAULT_WAIT_HOUR = 1
# using the default new day function the time of the next day will be:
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

Procedure **not recommended**, use appropriate [label](#time-label).

**Tip**: use [**after_spending_time**](Methods-for-closing-a-label#jump-after_spending_time) at the end

```renpy
python:
    new_day()
```

### New Houre manualy

Procedure **not recommended**, use appropriate [label](#time-label).

**Tip**: use [**after_spending_time**](Methods-for-closing-a-label#jump-after_spending_time) at the end.

```renpy
python:
    new_hour(3)
```

### Is Weekend
```renpy
if tm.is_weekend:
    # ...
```