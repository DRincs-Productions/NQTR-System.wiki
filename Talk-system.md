### Talk system

The Talk system is related to routines. As explained in [Routine system](Routine-system) the [TalkObject()](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk.rpy#L5) classes.

**IMPORTANT**: If not specified it will start [label talk](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L33) (explained: [here](#Talk-system-default))

```renpy
# This will start the default dialog
Commitment(chs={"alice" : None}, ...)
Commitment(chs={"alice" : TalkObject(bg_before_after="bg alice roomsleep"}, ...)
# Doing so will start label_talk of the TalkObject() class (explained later).
Commitment(chs={"alice" : TalkObject(bg_before_after="bg alice roomsleep", label_talk="talk_sleep")}, ...)
```

The TalkObject () class has no required parameters, and has the following parameters:

label_talk: is the label where the dialogue is located. 
ch_secondary: for group dialogs, you need to specify other chs besides the primary ch (in process).

bg_talk: is the image shown while speaking.

bg_before_after: by default when the dialogue is finished the image before the dialogue is shown. otherwise specify in the bg_before_after parameter the image you want to show after the dialog.

after_label_event: TODO:

###### Talk system default

As specified before if you don't specify label_talk in TalkObject() the default dialog will be started: first "label talk", after "label talk_menu".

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
