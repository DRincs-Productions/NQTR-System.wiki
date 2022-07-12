( **In Progress** )

**IMPORTANT**: If not specified it will start [label talk](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L33) (explained: [here](#Talk-system-default))

**IMPORTANT**: always close labels with: `call screen room_navigation` ( **[Undergoing Improvement](https://github.com/DRincs-Productions/NQTR-toolkit/issues/16)** )

Example:
```renpy
label talk_alice:
    # Costume Code
    call screen room_navigation
```

**IMPORTANT**: always close labels with: `call screen room_navigation` ( **[Undergoing Improvement](https://github.com/DRincs-Productions/NQTR-toolkit/issues/16)** )

**IMPORTANT**: in case no particular value is set, default icon will be set based on `id_choice`, Explained here: [Character icon](Character-icon)

![image](https://user-images.githubusercontent.com/67595890/178539932-feb4f443-64d8-4b24-a030-9e536c00d1e9.png)

The Talk system is related to routines. As explained in [Routine system](Routine-system) the [TalkObject()](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk.rpy#L5) classes.

```python
TalkObject(label_name="talk_sleep")
TalkObject(bg=None)
TalkObject(bg="bg alice terrace talk")
```


### Add an Talk Choice:

(**code-snippets**: `DR_TalkChoiceAdd`) 

```renpy
$ addTalkChoice(id_choice = "character_name", choice_text = _("Name"), label_name = "label_be_started", dict_choices = talkch_choices)
```

### Delete an Action

(**code-snippets**: `DR_TalkChoiceDel`) 

```renpy
$ delTalkChoice(id_choice = "character_name", choice_text = _("Name"), dict_choices = talkch_choices)
```


## Constants

```renpy
define DEFAULT_LABEL_TALK = "talk"
define DEFAULT_TALK_BUTTON_ICON = "/interface/action-talk.webp"
```

`DEFAULT_LABEL_TALK`: in case `label_name` is not set this label will be started

`DEFAULT_TALK_BUTTON_ICON`: in case `button_icon` is not use this icon

## Talk system default

As specified before if you don't specify `label_name` the `DEFAULT_LABEL_TALK` will be started: first [label talk](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L33), after [label talk_menu](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L10).

```renpy
default talkch_choices = {}

# label talk: is a label used to give the possibility to customize the dialog even more.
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

```renpy
# Opens the choice menu, with the various dialogs you can currently do with a ch
label talk_menu:
    # check if there is already a list of menu choices for talk_ch
    # if it does not exist it creates it
    if (talk_ch in talkch_choices.keys()):
        $ talk_choices = talkch_choices[talk_ch]
    else:
        $ talk_choices = []

    $ talk_choices.append((_("Back"), "talk_back"))
    $ menu_result = menu(talk_choices)
    # remove the item because otherwise every time I talk to a character more "Back" will be added (even if I have not understood why)
    $ talk_choices.remove((_("Back"), "talk_back"))
    $ del talk_choices
    jump expression menu_result
    return
```
