# Config System

***

## Overview
The config system in Display Lock takes the `SETTINGS` struct object and writes the binary data to a file with the `.DLOCK` extension. This file is written when the file closes to the users `roaming appdata folder`. This folder can be accessed by using `%APPDATA%\DisplayLock\settings.DLOCK`. This file location has been chosen to keep the program portable, meaning the user can drag the executable file anywhere on the desktop and it will still run.

***

## Settings Structure
Declared in `dispLib\include\common.g`

```c
struct SETTINGS
{
    char header[6];
    int version;
    BOOL minimize;
    BOOL foreground;
    BOOL borderless;
    BOOL fullScreen;
};
```


| Variable | Data Type | Description |
|:--------:|:---------:|:-----------:| 
| `header` | `char[]`  | The header for the config. This will always be set to `DLOCK\0` to ensure the file format is proper |
| `version` | `int` | Version of the config. When any thing is added to the `SETTINGS` struct or the file being saved, this number must be incremented in the string table in the resource file |
| `minimize` | `BOOL` | When the user has this checked, the program will minimize when the start button is pressed |
| `foreground` | `BOOL` | When this option is checked, the program will bring the selected window to the foreground |
| `borderless` | `BOOL` | When this option is checked, the program will convert the selected window to a borderless window style |
| `fullScreen` | `BOOL` | When this option is checked, the program will resize the window to the main monitor width |

