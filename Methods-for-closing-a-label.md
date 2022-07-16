( **[Undergoing Improvement](https://github.com/DRincs-Productions/NQTR-toolkit/issues/16)** )

It is important to pay attention to the way you close a label. The reason is that closing it incorrectly could cause the **game to end**, or not immediately seeing changes made using ill-advised methods (e.g., the wrong background or seeing a character icon in the wrong room).

Closing the label with `return` is **REALLY RISKY**.

## call screen room_navigation

In general use `call screen room_navigation`, this will make sure to bring the user to the navigation skim. 

```renpy
call screen room_navigation
```


**Pros**:
* Really light

**Cons**:
* **Not do any search to see if anything has been changed** in the meantime
* Will not start any [Event](https://github.com/DRincs-Productions/NQTR-toolkit/wiki/Routine-system#events)
* Will not start any [Closed Room](https://github.com/DRincs-Productions/NQTR-toolkit/wiki/Navigation-and-Map#closed-room)

## jump after_spending_time

**IMPORTANT**: don't need it if you use [Time Label](https://github.com/DRincs-Productions/NQTR-toolkit/wiki/Time-system#time-label)

Use this in case of manual time change.


(**code-snippets**: `DR_ActionAdd_in_dict`)

```renpy
jump after_spending_time
```

**Pros**:

**Cons**:

## call change_room(after_exit=True)

```renpy
```

**Pros**:

**Cons**:

## jump talk_end

```renpy
label talk_alice:
    # Costume Code
    jump talk_end
```

**Pros**:

**Cons**:
