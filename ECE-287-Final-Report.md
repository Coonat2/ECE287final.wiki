# Problem Description
This project was a study in how to apply digital filters to an audio signal. To do this, the audio codec on a DE2-115 FPGA board was used. To apply the filters, a series of buffers were used to grab and store digital audio signals. These signals were then manipulated using different algorithms that result in the desired filters. The desired filters in this case were highpass, lowpass, comb, and a moving average filters.

# BACKGROUND INFORMATION

In signal processing digital filters are often used to manipulate signals that have either been distorted in some way, or that have combined with unwanted signals. Filters are used primarily for audio and image processing, where audio is typically filtered in the frequency domain and imagery in the linear domain. In audio filtering, one can reduce background noise, adjust pitch and volume, amongst other things with relatively simple filters. In the case of imagery, filters produce strikingly different images than the original. For example, edges can be highlighted, colors can be smoothed out to simulate even lighting, etc.  For our project we focused solely on audio processing, implementing four basic audio filters on the Altera DE2-115. Audio was fed into the FPGA and filtered in real time, outputting to a desktop speaker. 




# THE FILTERS

For this project we implemented four separate filters: Low Pass, High Pass, Comb, and Moving average or Finite Impulse Response. All of the filters used a similar pattern of code to implement. For  all of these filters we stored the eight most recent bits of audio coming in. The bits can be expressed as discrete values as shown below. Where x[0] is the current bit entering the FPGA. 

                          x[n-7], x[n-6], x[n-5], x[n-4], x[n-3], x[n-2], x[n-1], x[n], x[0]


For each new bit of information that enters per clock cycle, the bits are shifted upwards accordingly: x[n-7] <= x[n-6], x[n-6 <= x[n-5], …. x[n]<= x[0].



Low Pass and high pass filters are filters that only allow lower or higher frequencies through, respectively. Using a frequency generator as the audio source demonstrates the effect quite well, whereas using music, the effects aren’t as easily recognized. For the low pass filter the bass and percussion will seem amplified with other components seeming diminished. In contrast, the high pass filter will have the exact opposite, the treble will stand out most and the bass will be greatly reduced. 

                      Figure 1 - Amplitude vs angular frequency of Low pass and High pass filters.

All pass filters use a common algorithm to achieve the desired results. Coefficients are placed in front of each stored bit of information and then divided by the total number of bits. 



These coefficients were determined using an online program Tfilter. The expected results of the filters along with the coefficients that were generated are shown in figure 2 and 3 below. It is important to note that the program recommended using a minimum 32 data points to produce a quality filter but the DE2-115 can not handle multiplication on that scale.  

                                Figure 2: Low Pass Filter response and coefficients

                                Figure 3: High Pass Filter response and coefficients
Next, an FIR filter was implemented. The FIR filter used was a moving average filter. It follows a similar algorithm as the low pass and high pass except that it doesn’t have any coefficients. It simply averages the current data point with the eight that came before it, reducing spikes in volume. This filter is especially helpful at reducing background noise as it partially eliminates large jumps in amplitude that aren’t consistent with quality audio. The figure below shows an unfiltered signal in blue, and the same signal after passing through an FIR filter. 


                                Figure 4: The result of an FIR filter on an arbitrary signal

The fourth and Final filter was a Comb Filter.  A Comb filter subtracts a previous data point with the current one to produce constructive and destructive interference. The effects vary with varying frequency as shown below. Based on our 8 bit delay, and our sampling rate, we saw the constructive and destructive tendencies shown in the figure below.


                          Figure 5 - Rough example of a comb filter’s behavior with varying frequency 


# DEMONSTRATION

# CONCLUSION

In conclusion, we successfully implemented the filters that we set out to at the start of this project. While the filters are easily  identifiable to the human ear, using more stored data points would greatly increase their effects. However, the Altera DE2-115 was the limiting factor in that regard. 



# CITATIONS

The files that allowed us to communicate to the AudioCodec (Wolfson WM8731 IC) are all proprietary to Austyn Larkin, a current senior at Miami University (OH). His project can be found here:https://github.com/Reenforcements/VerilogDE2115AudioFilters  The filters we developed were implemented into his architecture. The files exclusively developed by us are lowpassfilter.v, highpassfilter.v, COMB.v, MAVG.v.

In addition, all figures used in this report can be found by following the links below. 

Figure 1 - https://en.wikipedia.org/wiki/Filter_(signal_processing)#/media/File:Bandform_template.svg

Figure 2- https://medium.com/blueeast/how-to-use-moving-average-filter-to-counter-noisy-data-signal-5b530294a12e

Figure 3- http://recordingology.com/wp-content/uploads/2011/11/combfilterweb.jpg