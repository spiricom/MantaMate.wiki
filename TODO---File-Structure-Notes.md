12/13
TODO:

	1. Implement presets and composition mode: Two hexes remaining mode hexes are for composition mode (momentary save and toggled select/play/recall)
	2. Finish interaction modes (Implement start thing; Range bug, test in other GlobalModes) (remaining mode hex toggles between four)
	3. Generalize keyboard modes across inputs (Manta/Midi/Computer); MantaMate modes
	4. Glide / Subdivision 
	5. Joystick (dual joystick issue, USB sniffer) 
	6. Hot-plugging issues (need to be able to switch usb devices quickly)
	7. Integrate bootloader after we polish firmware


File structure:
   
### uhi_suchnsuch   
    + these files are called when a device is plugged in, and they start the process of "installing" the device, which involves allocating memory and other things. It then "enables" the device, and that function should just start the trans_report function and set any initialization that is device-specific (like the manta led control mode). It also calls the UHI_X_X_CHANGE function to set a variable to true letting the rest of the code know that a particular device has been plugged in. 
    + Once the "trans_report" function has been called, transactions begin via the uhd_ep_run function call, and when they are finished they call "report_reception". "report_reception" functions then put the data received into the proper place (our own buffers we can read) and starts the next transfer.  
    + The uninstall functions do the opposite of install.
    + One issue, currently, the UHI_X_X_CHANGE functions are mapped to our "ui_uhi_x_change" functions in the ui.c file. This mapping happens in conf_usb_host. These functions just set certain variables to say that something is plugged in or not, maybe they should live in main instead? conf_usb_host also maps the UHI_MIDI_RX_NOTIFY function to a function in our ui.c file, which should probably live in a separate midi-specific c file. 


### conf_usb_host does several things
     + it defines the list of devices that are supported in host mode (i.e. manta, midi, etc)
     + it contains the line that would allow us to define hub support (not sure what's involved in that)
     + it maps usb host function callbacks to our own user functions, like UHC_MODE_CHANGE. We should change where these point to make the structure more useful. Let's look closely at these functions and make them point somewhere useful.

### ui.c
    + Right now, this file has the functions that read bytes from the midi buffers for both device and host mode, and then calls the parseMIDI function (which lives in the noteProcess file). It also sends the midi messages messages from the mantamate when in device mode (via ui_my_midi_send). 
    + It also has a function called ui_process, which is called by "main_sof_action" in main.c  This function is called every UCB frame (2ms). Nonsensically, this ui_process function is only called if a midi device is plugged in (not anything else) and then it calls the my_midi_receive function to get data. It also includes some code where I was working on having an internal sequencer clock based on the USB clock. This will work, if we put it in the main sof function, not in something that is not called unless a midi device is plugged in. We need to consider whether ever having an internal sequencer is desirable. It would avoid wasting an external module to clock the MantaMate, but it opens up another interface issue of how to adjust the internal sequencer timing. (a preference?).   It also includes "ui_host_enum_event" which we may want to move to main and use for something more useful to make sure we are configuring things properly when a new device is plugged in. Basically, we need to remove this whole file, and put the useful functions into main or some other "general usb device/host handling" or "usb_handling.c " c file. 

### udi_cdc.c
    + this is poorly labeled, but it's the device-mode midi implementation (I based it on a CDC USB example). It handles the enabling, setting up, and data transfer on the USB for when the manta is plugged into a computer.  It just stores things in buffers right now, and the ui.c function called by ui_process actually does the parseMIDI stuff. 

### uhc.c
    + this is the part where the MantaMate sets up devices when it is operating in host mode. This code is unchanged from the library version. Check out uhc_enumeration_step14 to see where it checks which device has been plugged in. It runs through each of the "install" functions for all the possible devices and stops when it is able to successfully enumerate one. we can have "UHC_ENUM_EVENT" call a useful function to configure things once a device has been enumerated. Right now it just sets an unused variable in our ui_host_enum_event function in ui.c


### udc.c
    + handles the enumeration process when the MantaMate is acting as a device (plugged into a computer). We shouldn't need to edit this, I have not changed it from the library version.

### conf_usb.h 
    + The equivalent to conf_host_usb.h when in Device mode (plugged into a computer). This sets things like the name the MantaMate reports to the computer, and the VID and PID (need to be updated to the values Jeff purchased, not the Atmel defaults). 
    + Right now, this one calls main_sof_action, which lives in main, (whereas the host version calls ui_sof_action, which lives in ui.c). These should both perhaps call sof (start of frame) functions that are more clear, such as device_sof_action and host_sof_action, and both functions should live in main or in some dedicated usb_handling.c file. 



### ideas:
    + let's move the specific host and device class files (uhi_midi, udi_cdc, uhi_hid_manta, uhi_hid_joystick) out of the weird class folders to group them along with things like "sequencer_process". Let's move the associated _conf files as well. 

### uhi_hid_joystick.c handles enumeration of a joystick (via uhi_hid_joy_install)
    + checks if the device is a generic hid, but not a manta. If so, it assumes it's a joystick
    + parses the report descriptor to determine what the buttons and switches are and make memory available for them.
    + runs uhi_hid_joy_report_reception, which tries to map the input data to DAC outputs on the MantaMate. This should likely happen in a separate c file like the note_process one.  The enable function starts transfers, and each transfer calls the next "start transfer" at the end of the report reception function. Currently this assumes things like only 4 continuous controllers per joystick, which we need to change to understand things like the tether better. 

### uhi_hid_manta.c 


# LOG
   
## 12/12
- MantaMate accessories?
    - bluetooth midi product?
    - mini usb controller? triple-axis accelerometer/gyro + button controller. 

## 11/21
- fine tune (hold down keyboard note, octave and fine tune sliders appear)
- 

## 11/7
- Dual sequencer mode implemented 
- NoteStack and Sequencer abstractions implemented

### NEXT:
- Need to polish UI and solve notestack bug (32size stack remove)
- Implement split mode (two 16 steps). Modify Sequencer abstraction to limit sequencer cycle
- Implement 6 16-step.
- Implement Trigger mode. 
- Implement TIMERS for Rest/Trigger modes. 
- Implement Arpeggiator mode 

## 10/27    

Keyboard Pitch/Layout Programming Mode:
     - enter mode through panel button
     - hold down key (keyboard appears on other hexagons)
     - select pitch on keyboard
     - select octave on top slider
     - select light setting on bottom slider
     - release key to set
     - maybe undo option 

For 32-step sequencer(s):
     - 4 Interaction Modes: edit, toggle, range,  arpeggiator/quantized (only step on touched hex)

“Record” Mode: user can tap hexes at his/her own rate to create unique sequence (with custom lengths)
     - use array of lengths to repeat step
     - or, every note has array of steps? 😮 ahhhh (dynamic memory management)

For 6 independent 16-step sequencers:
     - 4 Interaction Modes: toggle, jump-to-step (all sequencers), jump-to-step (only current sequence), play trigger  

## before 10/27

create structure for "additional modes" that substitute for the keyboard

work up necessary structures for "dual mode"

design algorithms for up/down/updown/random/randomwalk, etc

Glide + new rest position

Fix bug where stepping doesn't start (find bug in ordered touch mode)

Fix bug where when you remove a step you're currently on it get stuck on there

Link octave slider and octave button

Make octave slider/button update the octave right away, don't require reselecting note

Interaction modes - range mode, arpeggiator mode, toggle mode, start sequence at given block

Write fancy (or not so fancy depending on laziness) LaTeX manual to explain menu 

Composition mode -- store patterns and select patterns
     Hold a button to select a new pattern but only at the end of the      current sequence

// cv1, cv2, keyboard pitch, note/rest, toggled, cv3, cv4, octave, length, keyboard_hexagon
