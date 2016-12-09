Functionality for the preset modes on the MantaMate 7-seg display panel.

Key guide for interpreting presets on the 7-seg. Development guide (not yet implemented)

## Main Preset (strictly based on what's displayed

### Plug in Manta
* 00 (default) = sequencear
* 01 = keyboard mono
* 02 = keyboard duophonic
* 03 = keyboard triophonic
* 04 = keyboard tetraphonic
* 05 = single triggers on bottom 12 sensors
* 06 = single CV outs on bottom 12 sensors
* 10 - 99 = user presets
when you hit save and you were on 00, it jumps to 10
when you hit save and you are on 10-99 it stays where it was
recalling preset 00 is a blank sequencer

### Plug in USB midi keyboard
* 01 (default) = keyboard mono
* 02 = keyboard duophonic
* 03 = keyboard triophonic
* 04 = keyboard tetraphonic
* 05 = single triggers on midi note 60-72

### Plug in joystick
* 00 (default) = whatever mapping it decides

### Plug in computer
* 01 (default) = keyboard mono
* 02 = keyboard duophonic
* 03 = keyboard triophonic
* 04 = keyboard tetraphonic
* 05 = single triggers on midi note 60-72
* 06 = low resolution CVs on CC# (7-bit mode for easy DAW control)


## Preset Preferences

Preset preferences are defined by the preset you are on as well as the button preference options.
As of now, there are up to two preference options depending on what preset you are on.

### Plug in Manta
#### Preset 01-04 (keyboard mapped modes)
* Scale
* Hex-to-note-map, as in keyboard style/accordion/fifths/etc.

#### All other presets
* Scale

### Plug in keyboard
#### All presets but trigger/CV
* Scale

### Plug in computer
#### All presets but trigger/CV
* Scale

## Saving and loading presets

* When you modify a preset, in order to avoid unintentionally leaving to another preset and losing saved progress, when you move to another preset the 7-seg will flash and stay in the same preset until you either A) save or B) hit up/down again in order to continue without saving.