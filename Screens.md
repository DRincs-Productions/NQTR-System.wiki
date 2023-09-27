# Screens

NQTR gives the recommended screens, but you can use your own screens.

## Quest memo button

For custom this button is in development: https://github.com/DRincs-Productions/NQTR-System/issues/87

## Character Info button

You can see a Character Info button in a test project, but it is not implemented in NQTR.
This button call the label `open_characters_info` if exist.

So you can create your own screen or I reccomand to use [DS-toolkit](https://github.com/DRincs-Productions/DS-toolkit).

exemple to connect the button to the DS screen:

```renpy
label open_characters_info:
    call screen menu_userinfo
```

## Inventory button

You can see an Inventory button in a test project, but it is not implemented in NQTR.
This button call the label `open_inventory` if exist.

So you can create your own screen.

## Smartphone button

You can see a Smartphone button in a test project, but it is not implemented in NQTR.
This button call the label `open_smartphone` if exist.

So you can create your own screen.

