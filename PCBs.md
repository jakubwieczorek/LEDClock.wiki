## 4 PCBs
  - 4.1 [Bar PCB](#bar)
    - 4.1.1 [First release](#first_release)
    - 4.1.2 [Second release](#second_release)
  - 4.2 [BLDC controller PCB](#bldc)

<a name="bar" />

### 4.1 Bar PCB

<a name="first_release" />

#### 4.1.1 First release

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/3.jpg" width="700" />
</p>

<p>Schematic is available under this link <a href="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/spectral_clock_schema.pdf">Download PDF</a>.</p>
<a name="bldc" />


In this schema are a few mistakes which I have to mention here. 

1. First of all at the beginning of the project I decided to use RGD diodes WS2812B. That circuits were really difficult to control and I came into idea how to do it in best way after creating circuit boards. The best way in my opinion is to use PWM, but to use PWM there is need to use one pin with timer, which I've not led to the input pin of the WS2812B. So I had to use simple diodes 0603, which in some way I was able to solder into WS2812B place. In the second version which is almost created, the problems will be solved. 
2. UART TX pin on PCB is in PA11, but should be PA9. Fortunately that pin isn't used at all. 
3. HC05 should be powered by 3,3V not 5V
4. C47 pin 2 should be shorted to Q1 pin 2, so the catode of the phototransistor - the mistake is in PCB not in schema. 

To more details please clone the repository check it out on your own via Altium. The subproject is in schema/spectral_clock folder in root directory of the project.

<a name="second_release" />

#### 4.1.2 Second release

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/second_release_pcb_bar.png" width="700" />
</p>

Bugs mentioned in first release like C47 pin not shorted to Q1 or HC05 powered by 3.3V instead of 5V are fixed now. Additionally PCB size itself has been reduced 3 times.

<p>Schematic is available under this link <a href="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/schema_release_2.pdf">Download PDF</a>.
</p>

### 4.2 BLDC controller PCB

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/4.jpg" width="700" />
</p>

<p>Schematic is available under this link <a href="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/bldc_driver_schema.pdf">Download PDF</a>.
</p>

To more details please clone the repository check it out on your own via Altium. The subproject is in schema/bldc_driver folder in root directory of the project.