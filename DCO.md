The Juno 106 DCO can produce band-limited pulse and/or sawtooth waveforms.

TBC

#Waveforms
##Pulse
* A value of 0 gives a normal square wave (50:50 duty cycle).
* A value of 5 gives 25:75 duty cycle.
* A value of 10 gives 15:85 duty cycle.

If the "PWM Mode Switch" is in the "LFO" position then the LFO modulates the pulse-width. I would guess that it modulates the width relative to the current setting of the "Pulse Modulation Knob".

TBC

##Sawtooth
Note: One diagram in the user manual shows this as a ramp-up, and another as a ramp-down wave. I think that this would effect how the sound of patches that have a very short attack time.
TBC

##PWM Mode Switch
TBC

##PWM (Pulse Modulation Knob)
TBC

##LFO (Modulation Knob)
TBC

##Range Selector

#Problems with original project
* Levels
** It looks like the Pulse and Sawtooth sources each have a maximum gain of 0.5 - and the SUB and NOISE sources have a maximum gain of 1.0.
** If you select Pulse and Sawtooth at the same time then the volume is doubled (0.5 + 0.5). On the original hardware, it sounds like a single waveform has the same volume as when both are selected.
** TODO - check if the levels should be logarithmic.
** TODO - check the max levels of SUB and NOISE, relative to the main waveform.
** TODO - is the overall level of the source sources to loud? Possible risk of distortion?
* Pulse waveform
** This was implemented based on my [PulseOscillator project](https://github.com/pendragon-andyh/WebAudio-PulseOscillator). It is likely that this suffers from excessive aliasing.

#Suggestions
TBC