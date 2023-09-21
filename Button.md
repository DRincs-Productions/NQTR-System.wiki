# NQTR Button

[Button](https://github.com/DRincs-Productions/NQTR-System/blob/main/pythonpackages/nqtr/button.py) is a component that is extended by other classes.

## Properties

* `name: Optional[str] = None`
* `label_name: Optional[str] = None`
* `button_icon: Optional[str] = None`
* `button_icon_selected: Optional[str] = None`
* `disabled: Union[bool, str] = False`: ***If is string***: you can put a key of flags ( the sistem get the value of flag). Explained here: [Flags - Ability to edit flags in constants](https://github.com/DRincs-Productions/renpy-utility-lib/wiki/Flags#ability-to-edit-flags-in-constants)
* `hidden: Union[bool, str] = False`: ***If is string***: you can put a key of flags ( the sistem get the value of flag). Explained here: [Flags - Ability to edit flags in constants](https://github.com/DRincs-Productions/renpy-utility-lib/wiki/Flags#ability-to-edit-flags-in-constants)
* `default_label_name: Optional[str] = None`: used only by the system

### Picture in Background

Most classes that extend [NQTR Button](Button) have the ability to be used as a [Picture in Background](#picture-in-background)

This option allows you to add an image with the button function to a specific location.
This is very useful for adding elements in the room that you want to interact with. (For example: TV, character, doors...)

To use this option just give a value to picture_in_background instead of button_icon.  
In case both are valued you will see 2 pictures the [NQTR Button](Button) and [Picture in Background](#picture-in-background)

The following properties are used only for  [Picture in Background](#picture-in-background):

* `picture_in_background: Optional[str] = None`
* `picture_in_background_selected: Optional[str] = None`
* `xalign: Optional[Union[int, float]] = None`
* `yalign: Optional[Union[int, float]] = None`
