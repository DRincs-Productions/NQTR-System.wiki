[Button](/DRincs-Productions/NQTR-System/blob/main/pythonpackages/nqtr/button.py) is a component that is extended by other clessi (the classes that extend it year its functions and properties)
## Properties
* `name: str` (requirement):
* `label_name: str`: onClick label
* `disabled = False` (bool | str):
* `hidden = False` (bool | str):
* `button_icon: str`:
* `button_icon_selected: str`:

## Picture in Background  

This option allows you to add an image with the button function to a specific location.
This is very useful for adding elements in the room that you want to interact with. such as TV, character, or doors

The following properties allow an image button to be attached to the position xalign yalign.    
In case there is both `button_icon` and `picture_in_background` the system will show both where it makes sense to do so.    

* `picture_in_background: str`:
* `picture_in_background_selected: str`:
* `xalign: int`:
* `yalign: int`:
