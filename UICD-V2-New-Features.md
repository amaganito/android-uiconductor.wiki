

UICD team added multiple improvements and new features to UICD to help improve
the efficiency of creating automated test cases.

## Expand Workflow From Compound

User's now have the ability to expand compounds in the workflow by clicking the
"+" on the compound they want to view.
![Expand Workflow](https://github.com/amaganito/android-uiconductor/blob/master/images/compound_workflow.gif)

## Global Variable Settings

Users can now set Global Variables locally in UICD.

Just Click **Global Variable Settings** and add variables.

Note: This is for local use only. When you setup the continuous run on MH/TF,
you need set the variable in the BUILD file. See the following example:

![Global Variable Settings](https://github.com/amaganito/android-uiconductor/blob/master/images/global_variable.png)

To pass Global Variables in Mobile Harness you can add this to your BUILD file.

```python

  params = {
    . . .
        "nuwa_global": "$$uicd_key1=value1, $$uicd_key2=value2",
    . . .
    },
```

## Virtual Device

UICD now supports Cuttlefish.

![Cuttlefish Support](https://github.com/amaganito/android-uiconductor/blob/master/images/cuddlefish.png)

## Search

Easily search for tests cases and folders in your workspace.

![search feature](https://github.com/amaganito/android-uiconductor/blob/master/images/search_feature.gif)

## Play Speed

Speed up and slow down tests when playing workflow.

Half Speed                                                                            | Full Speed
:-----------------------------------------------------------------------------------: | :--------:
![half speed](https://github.com/amaganito/android-uiconductor/blob/master/images/slow_speed.gif) | ![full speed](https://github.com/amaganito/android-uiconductor/blob/master/images/images/fast_speed.gif)

## Buttons

UI improvements and added two new buttons.

*   Overview button
*   Back button

## Import Project

Users now have the capability to import other user's projects.

### Import Zip Project

WARNING: This is still being worked on!

### Export Project Zip

WARNING: This is still being worked on!