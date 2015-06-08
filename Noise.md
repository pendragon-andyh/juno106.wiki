I found a web page that describes a clone of the juno's filter chip.  It noted that the noise source was low-pass filtered to 5kHz.  I think that the most efficient way to emulate this is to set the AudioBufferSource's playbackRate paramter to 0.25 ((5000 * 2) / sample-rate).

TBC