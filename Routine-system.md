
![Routine](https://user-images.githubusercontent.com/67595890/178110207-3b0d2932-dd08-4937-8897-47b65c70b33d.jpg)

## Commitment

The [Commitment class](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/routine.rpy) is the fundamental element.

![image](https://user-images.githubusercontent.com/67595890/178352676-426ed046-e5be-4b98-8a23-444513d1c19c.png)

### Add an Commitment in [dictionary](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/routine_value.rpy)

**Recommended**

(**code-snippets**: `DR_CommitmentAdd_in_dictRoutine`)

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
```

These are the fixed routines in case there are no sp_routines for NCP at the current time, then the NCP will have to perform df_routines.
Do not have a deadline.

ATTENTION cannot be an event (a scene that starts as soon as the MC is in that room at that time), only sp_routines can be events.

###### Special routine

```renpy
default sp_routine = {}
```

Initially it will be voting and during the game routines will be added to change the position of the characters.

They are added after completing missions or for some other reason.

If there is another commitment in the default routine at the same time, it will be "overwritten"
