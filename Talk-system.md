
***IMPORTANT***: If not specified it will start [label talk](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L33) (explained: [here](#Talk-system-default))

***IMPORTANT***: in case no particular value is set, default icon will be set based on `choice_character`, Explained here: [Character icon](Character-icon)

---

![image](https://user-images.githubusercontent.com/67595890/178539932-feb4f443-64d8-4b24-a030-9e536c00d1e9.png)

The Talk system is related to routines. As explained in [Routine system](Routine-system) the [TalkObject()](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk.rpy#L5) classes are used to customize the dialogues.

This class extend ( have all properties and methods of ) Button class, is very important read the [NQTR Button wiki](Button).

```python
TalkObject(name = "talk_sleep", label_name = "talk_sleep")
TalkObject(name = "talk", conversation_background = None)
TalkObject(name = "talk_alice_terrace", conversation_background = "bg alice terrace talk")
```

## Constants

```renpy
define DEFAULT_LABEL_TALK = "talk"
define DEFAULT_TALK_BUTTON_ICON = "/nqtr_interface/action-talk.webp"
```

`DEFAULT_LABEL_TALK`: in case `label_name` is not set this label will be started

`DEFAULT_TALK_BUTTON_ICON`: in case `button_icon` is not use this icon

## Talk system default (Recommended)

As specified before if you don't specify `label_name` the `DEFAULT_LABEL_TALK` will be started: first [label talk](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L33), after [label talk_menu](https://github.com/DRincs-Productions/NQTR-toolkit/blob/main/game/tool/action_talk_label.rpy#L10).

```renpy
default conversations = {}

# label talk: is a label used to give the possibility to customize the dialog even more.
label talk:
    if (conversation_image != None):
        scene expression (conversation_image) as bg

    if(current_conversation_character == None):
        call error_label
        call screen room_navigation

    # Costume Code
    if(current_conversation_character == "alice"):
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
    # check if there is already a list of menu choices for current_conversation_character
    # if it does not exist it creates it
    if (current_conversation_character in conversations.keys()):
        $ talk_choices = conversations[current_conversation_character]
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

### Add an Talk Choice in DEFAULT_LABEL_TALK

(**code-snippets**: `DR_TalkChoiceAdd`)

```renpy
python:
    add_conversation_choice(choice_character = character_name, choice_text = _("Name"), label_name = "label_be_started", dict_choices = conversations)
```

### Delete an Action in DEFAULT_LABEL_TALK

(**code-snippets**: `DR_TalkChoiceDel`)

```renpy
python:
    del_conversation_choice(choice_character = character_name, choice_text = _("Name"), dict_choices = conversations)
```

## Add phrase when the conversation ends

If you want to add phrase when the conversation ends, you can use the label `talk_back_custom`.

For example:

```renpy
# Display a random phrase and then end the conversation
label talk_back_custom:
    $ num = renpy.random.randint(1, 7)
    if num == 1:
        mc "OK, I'm off. See you."
    elif num == 2:
        mc "It's getting late. See you."
    elif num == 3:
        mc "Sorry, but I have to go now. Bye."
    elif num == 4:
        mc "Good talk. We should do this more often."
    elif num == 5:
        mc "I just remembered something. Gotta go! Bye."
    elif num == 6:
        mc "I won't keep you any longer. Bye."
    elif num == 7:
        mc "I was supposed to tell you something else.... But I can't remember."
        mc "When it comes back to me I'll let you know, bye."

    $ del num
    return
```
