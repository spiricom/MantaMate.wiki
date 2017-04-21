Functionality for the preset modes on the MantaMate 7-seg display panel.

Key guide for interpreting presets on the 7-seg. Development guide (not yet implemented)

## Main Preset (strictly based on what's displayed)

### Plug in Manta
* 00 (default) = sequencer
* 01 = keyboard mono
* 02 = keyboard duophonic
* 03 = keyboard triophonic
* 04 = keyboard tetraphonic
* 05 = single triggers on bottom 12 sensors
* 06 = single CV outs on bottom 12 sensors
* 07-09 = combinations of triggers, CV outs, sliders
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
* 07 = High resolution CVs instead of pitch


## Preset Preferences

Preset preferences are defined by the preset IFF you are on a saved preset, otherwise they are defined by the preset preferences globally. In other words, if you are on preset 00-09, you have a global preference setting of scale/hex-to-note-map then when you save a preset it saves with that CURRENT global preference, but is recalled with whatever preference it was saved with.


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

### Saving a preset
* Save button does nothing unless in sequencer (preset 00, 10-99 while Manta is plugged in).
* When you hit save, the number on the 7-seg begins to flash. you can then navigate between preset 10-99 to choose a save slot. If the preset already has a saved preset there, the right decimal point will on (non-flashing) to indicate the slot is already in use (otherwise the decimal point light is off). 
* If you hit save while in preset 00 (blank sequencer slot), you jump to the lowest empty (non-written) preset slot. If all slots have been written to, then go to slot 10.
* Hit save again, saves the preset in that slot, navigates the user to that slot and stops the 7-seg flashing.
* When you modify a preset, in order to avoid unintentionally leaving to another preset and losing saved progress, when you move to another preset the 7-seg will flash and stay in the same preset until you either A) save or B) hit up/down again in order to continue without saving.


## Possible Randomized Initial Preset Memory
On boot
* Check if first boot byte is written, if not
* Randomize all 10-99 presets
* Write a special value to first EEPROM byte to indicate first boot occurred

This requires each preset has an indicator byte whether or not user has stored in the slot to distinguish between non-stored and stored presets.