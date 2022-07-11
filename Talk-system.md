**IMPORTANT**: If not specified it will start [label talk](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L33) (explained: [here](#Talk-system-default))

The Talk system is related to routines. As explained in [Routine system](Routine-system) the [TalkObject()](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk.rpy#L5) classes.

```python
TalkObject(label_name="talk_sleep")
TalkObject(bg=None)
TalkObject(bg="bg alice terrace talk")
```
## Constants

```renpy
define DEFAULT_LABEL_TALK = "talk"
define DEFAULT_TALK_BUTTON_ICON = "/interface/action-talk.webp"
```

`DEFAULT_LABEL_TALK`: in case `label_name` is not set this label will be started

`DEFAULT_TALK_BUTTON_ICON`: in case `button_icon` is not use this icon

## Talk system default

As specified before if you don't specify label_talk in TalkObject() the default dialog will be started: first [label talk](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L33), after "label talk_menu".

```renpy
default talkch_choices = {}

label talk:
    if (talk_image != None):
        scene expression (talk_image) as bg

    if(talk_ch == None):
        call error_label
        call screen room_navigation

    # Costume Code
    if(talk_ch == "alice"):
        mc "Hi [a]"
        a "Hi, can you tell me something?"
    else:
        "Now is busy test later."

    call talk_menu
    jump talk_end
```

label talk: is a label used to give the possibility to customize the dialog even more.

label talk_menu: is a label that shows the choices contained in talkch_choices.

To add the choices in talkch_choices:

```renpy
addTalkChoice(ch = "alice", choice_text = _("About the Ann"), label = "stage_talkalice")
```

To remove the choices in talkch_choices:

```renpy
delTalkChoice(ch = "alice", choice_text = _("About the Ann"))
```
