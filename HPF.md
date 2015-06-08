TBC

There are 4 settings:
* 0 - Lower frequencies are boosted (What is the frequency? And how much is the boost).
* 1 - No processing.
* 2 - Reduce frequencies below xxxx (What is the frequency? What is the reduction?).
* 3 - Reduce frequencies below xxxx (What is the frequency? What is the reduction?).

If "1" is selected then we can potentially optimise the implementation by skipping this node.

http://sequence15.blogspot.co.uk/2008/10/why-does-juno-60-sound-different-from.html tells us:
* The position of the HPF on the front-panel suggests that it sits between the DCO and VCF in each of the Juno's 6 voices.
* However there is only 1 HPF circuit - and it sits between the summed-voices and the chorus unit. You can clearly see this on the block diagram in the Service Manual.
* Setting "0" uses a low-pass filter.

Note: The low-shelf and high-shelf filter modes may be more useful than the low-pass and high-pass filter modes (because you get control of the gain). 