# Noise floor Measurement


For measuring the nois floor i followed the idea of Claudio IN3OTD (http://www.qsl.net/in3otd/ham_radio/Hermes-Lite/RX_meas.html).

Quoted from his site:

" Since measuring the MDS with the standard method of adjusting the external signal generator level is quite time consuming, even when automated, the noise floor was also measured in a simpler way, recording the noise power over frequency and then injecting a known signal to determine the actual overall RX chain gain, so that the measured audio power could be referenced to the antenna input. "


He is using quisk and likes the linux os. I have problems to get the quisk running for the radioberry so i decided to make a solution for windows (w10).

Iam using Powersdr, and a c# program (see [NF](https://github.com/pa3gsb/RadioBerry/tree/master/CSharp-NoiseFloor)).

The dot net framework contains out of the box serial port control which is used to control powersdr via the CAT control and iam using a NWT-FA signal generator which can also be controlled via  rs232 protocol.

The result of the measurement is plotted by using gnuplot.

Powersdr settings:
* NR, NB, ANF set off
* S-ATT = 0
* AGC Gain Max
* AGC slow
* AVG on
* Display refresh rate 60fps.
* Dither on (resulting in 19db gain)

The c# app:

![noise floor ](https://github.com/pa3gsb/RadioBerry/blob/master/CSharp-NoiseFloor/NoiseFloorApp.png)

After running the result is put in a file, the data is presented by running the plot file ([plot definition](https://github.com/pa3gsb/RadioBerry/blob/master/CSharp-NoiseFloor/plotdef.txt)) in gnuplot.

Resulting in:

![noise floor measurement](https://github.com/pa3gsb/RadioBerry/blob/master/CSharp-NoiseFloor/noise%20floor%20radioberry.png)

