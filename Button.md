[Button](/DRincs-Productions/NQTR-System/blob/main/pythonpackages/nqtr/button.py) is a component that is extended by other classes (the classes that extend it have its own functions and properties)
## Properties
* `name: Optional[str] = None`
* `label_name: Optional[str] = None`
* `button_icon: Optional[str] = None`
* `button_icon_selected: Optional[str] = None`
* `disabled: Union[bool, str] = False`
* `hidden: Union[bool, str] = False`
* `default_label_name: Optional[str] = None`

## Picture in Background  

This option allows you to add an image with the button function to a specific location.
This is very useful for adding elements in the room that you want to interact with. such as TV, character, or doors

The following properties allow an image button to be attached to the position xalign yalign.    
In case there is both `button_icon` and `picture_in_background` the system will show both where it makes sense to do so.    

* `picture_in_background: Optional[str] = None`
* `picture_in_background_selected: Optional[str] = None`
* `xalign: Optional[Union[int, float]] = None`
* `yalign: Optional[Union[int, float]] = None`
