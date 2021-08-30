Here I am recording my progression from research to prototyping to a final working design of my glucometer. 
1. Research
Using the dielectric value of blood varied by glucose to measure capacitance has been an establish, tried and unsuccessful method of measuring glucose. It was only once I stumbled upon this paper "https://aip.scitation.org/doi/pdf/10.1063/1.5116059" I realized this research team has validity to a new method of measuring blood glucose. 

Their main principle work on several new realizations

a. Instead of using a static voltage, a low frequency (1khz) waveform was used to which the impedance correlates linearly with glucose concentration 

b. By using a sine wave instead of a static dc voltage, the flaws of the previously established methods are gone such as stray capacitance effect, 
    and other noise like other conductor vicinity effect. Though noise is not as much of an issue in this setup a band pass filter is used in case of 
    extraneous cases. 

2. breadboard prototyping and proving their research 
I designed my own circuit based on the paper's unusual way they use an opamp.
https://github.com/chrisshum/capacitive-glucometer/blob/main/Wikimages/circuit.PNG?raw=true

On the left you can see the 555 timer I used to create square waves then the opamps to bias the square wave from 0-5v to -2.5v to 2.5v. Next the waveform goes through three low pass filters to become the 1khz sinewave that I used as my input signal.
Once the waveforms go through the two capacitors at the top 20pf human finger, and 0.3pf same capacitor but with air. it then needs to get converted from a sine wave to a stable voltage signal. 
At the bottom I created two full wave rectifiers to convert the signal to a positive voltage, then I used capacitor smoothing to bring the voltage values to a stable voltage that the ADC pins on a microcontroller can read. 


3. design of physical capacitor 

4. using a esp 32 microcontroller 

5. integration of microcontroller with circuit with the retirement of the 555 timer. 

