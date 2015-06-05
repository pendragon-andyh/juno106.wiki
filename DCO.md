#Overview
The Juno 106 DCO can produce band-limited pulse and sawtooth waveforms. TBC

#Controls
##Waveforms
###Pulse
* A value of 0 gives a normal square wave (50:50 duty cycle).
* A value of 5 gives 25:75 duty cycle.
* A value of 10 gives 15:85 duty cycle.

If the "PWM Mode Switch" is in the "LFO" position then the LFO modulates the pulse-width. I would guess that it modulates the width relative to the current setting of the "Pulse Modulation Knob".

TBC

###Sawtooth
Note: One diagram in the user manual shows this as a ramp-up, and another as a ramp-down wave.
TBC

##PWM Mode Switch
TBC

##PWM (Pulse Modulation Knob)
TBC

##LFO (Modulation Knob)
TBC

##Range Selector

#Problems with original project
##Levels
* If you select Pulse and Sawtooth at the same time then the volume is doubled. We need to add a gain node that halves the volume.
* The levels of the SUB oscillator and NOISE seem to loud in relation with the DCO.
* TODO - check if the levels should be logarithmic.

#Suggestions
TBC