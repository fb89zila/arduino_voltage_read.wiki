# Memory usage

> **ATmega328P** has 2048 byte of SRAM available  

The compiled code including constant variables (start-/end-time) use 210 byte.  
Each sample is a short integer meaning they use 2 byte each.  

This makes the theoretical limit:  
<img src="https://latex.codecogs.com/svg.image?\color{white}\dfrac{2048\text{&space;byte}-210\text{&space;byte}}{2\frac{\text{byte}}{\text{sample}}}=919\text{&space;samples}" alt="(2048 byte - 210 byte) / (2 byte/sample) = 919 samples" />

&nbsp;  

# Sampling rate

## About the Analog-to-Digital converter and `analogRead()`
The A-D converter has a conversion time of 65-260μs and a 10-bit resolution (<code>voltage &rarr; {0, …, 1023}</code>). Only positive voltage is read.  

In the [reference of `analogRead()`](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/#) the time to read an analog input is stated to be 100μs.  

However in a test with 30 measurements each containing 100 samples and a delay of 980μs the following was the case:  
```
average time of taking a sample in each measurement ([time after samples - time before samples], values in μs):
[979.28,  979.52,  979.72,  979.4,   979.32,
 979.72,  979.6,   979.2,   979.8,   979.72,
 979.4,   979.72,  979.56,  979.36,  979.72,
 979.56,  979.4,   979.72,  979.52,  979.36,
 979.52,  979.44,  979.6,   979.28,  979.6,
 979.4,   979.4,   979.68,  979.36,  979.6]

average time of a sample: 979.516μs
```
> `analogRead()` does not take any time?

&nbsp;  

### **For the following calculations the read time will be assumed to be as given in the reference.**

&nbsp;  

## Possible delay

The **ATmega328P** has a default clock of 16MHz with 1MIPS per 1MHz meaning that one clock takes:  
<img src="https://latex.codecogs.com/svg.image?\color{white}\dfrac{1}{16\text{&space;MHz}}&space;=&space;6.25&space;\cdot&space;10^{-8}\text{&space;s}&space;=&space;62.5\text{&space;ns}" alt="1 / 16 MHz = 6.25 * 10^(-8)s = 62.5ns" />

That also means that the minimal delay, which is one NOP operation, is 62.5ns, while with given functions the smallest ***accurate*** delay (see Notes and Warnings of [`delayMicroseconds()`](https://www.arduino.cc/reference/en/language/functions/time/delaymicroseconds/)) is 3μs.

&nbsp;  

## Quantities

|Quantity|Symbol|Unit|Derivations from other quantities of this table|
|:-:|:-:|:-:|:-:|
|Signal frequency|f|Hz|1 / T|
|Period|T|s|-|
|Sample rate|f<sub>s</sub>|Hz|1 / T<sub>m</sub>|
|Sample time|T<sub>s</sub>|s|t<sub>s</sub> + t<sub>d</sub>|
|Read time|t<sub>r</sub>|s|~0.0001 (`analogRead()`)|
|Delay|t<sub>d</sub>|s|-|
|Samples per period|n<sub>S/P</sub>|-|T / T<sub>m</sub>|

&nbsp;  

## Calculating maximal delay

The amount of samples per period can be calculated as follows:  
<img src="https://latex.codecogs.com/svg.image?\color{white}n_{S/P}&space;=&space;\dfrac{T}{T_s}&space;=&space;\dfrac{1}{f&space;\cdot&space;T_s}&space;=&space;\dfrac{1}{f(t_r&space;&plus;&space;t_d)}" alt="n_{S/P} = \dfrac{T}{T_s} = \dfrac{1}{f \cdot T_s} = \dfrac{1}{f(t_r + t_d)}" />

Based on this, the delay can be calculated with:  
<img src="https://latex.codecogs.com/svg.image?\color{white}t_d&space;=&space;\dfrac{1}{n_{S/P}&space;\cdot&space;f}&space;-&space;t_r" alt="https://latex.codecogs.com/svg.image?\color{white}t_d = \dfrac{1}{n_{S/P} \cdot f} - t_r" />

Calculating the maximal delay using the [sampling theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem):  
<img src="https://latex.codecogs.com/svg.image?\color{white}2&space;\cdot&space;f&space;\le&space;f_s&space;\quad&space;\Rightarrow&space;\quad&space;T_s&space;\le&space;\dfrac{1}{2&space;\cdot&space;f}&space;\quad&space;\Rightarrow&space;\quad&space;t_d&space;\le&space;\dfrac{1}{2&space;\cdot&space;f}&space;-&space;t_r" alt="2 \cdot f \le f_s \quad \Rightarrow \quad T_s \le \dfrac{1}{2 \cdot f} \quad \Rightarrow \quad t_d \le \dfrac{1}{2 \cdot f} - t_r" />

This means there should be at least 2 samples per period.  
In an example with a signal frequency of 50Hz, the delay for 2 samples is:  
<img src="https://latex.codecogs.com/svg.image?\color{white}t_d&space;=&space;\dfrac{1}{2&space;\cdot&space;50Hz}&space;-&space;100\mu&space;s&space;=&space;9.9ms" alt="t_d = \dfrac{1}{2 \cdot 50Hz} - 100\mu s = 9.9ms" />

However as seen [here](https://www.geogebra.org/m/k82afmtr) there should be more than 2 samples to accurately display a voltage-time curve.

&nbsp;  

## Calculating the highest possible signal frequency

For the calculation of the maximal signal frequency no delay is used.  
<img src="https://latex.codecogs.com/svg.image?\color{white}t_d&space;\le&space;\dfrac{1}{2&space;\cdot&space;f}&space;-&space;t_r&space;\quad&space;\Rightarrow&space;\quad&space;f&space;\le&space;\dfrac{1}{2&space;\cdot&space;t_r}&space;=&space;\dfrac{1}{2&space;\cdot&space;100\mu&space;s}&space;=&space;5kHz" alt="t_d \le \dfrac{1}{2 \cdot f} - t_r \quad \Rightarrow \quad f \le \dfrac{1}{2(t_r + t_d)} = f \le \dfrac{1}{2 \cdot 100\mu s} = 5kHz" />

In conclusion the highest possible signal frequency that permits a discrete sequence of samples is 5kHz.
