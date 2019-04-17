## 3 Hardware
  - 3.1 [Description](#description)
  - 3.2 [Power supply](#power)
    - 3.2.1 [Battery](#battery)
    - 3.2.2 [Contact power supply](#contact)
    - 3.2.3 [Contactless power supply](#contactless)
  - 3.3 [Bar](#bar)
  - 3.4 [Driver](#driver)
<a name="description" />

### 3.1 Description
Hardware is built mainly from wooden cover with M3 screws. The construction is solid and well balanced by the nuts located on the bar. On the picture below is overall device view. 
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/overall.JPG" width="900" />
</p>

<a name="power" />

### 3.2 Power supply
This is one of the most important details in the project **Spectral clock**. Bar on which are microcontroller, diodes and whole circuits of the project is rotating with relatively big velocity, so it is impossible to supply them by wires. It is necessary to invent different way to give energy to the system. There are 3 possible scenarios.

<a name="battery" />

#### 3.2.1 Battery
One of the simpliest way is to use 5V battery. Potentialy it could be located on the bar itself, but for sure it will increase the weight of the construction what from the other hand will decrease the speed of the engine. Second point is weighting the bar. With the velocity which the engine reaches if the bar is not balanced equaly it will start to vibrate and oscillate. The problem is real and even without battery, the bar is not ideally balanced, what cause that the whole constuction is starting to move and generate noise.

<a name="contact" />

#### 3.2.2 Contact power supply
This option was used in the first version of the project. The idea is to use charger with two exposed wires, which will all the time slide for the copper surface permanently connected to the bar. The circular shaped surface had scraped off line which seperated the positive potential from the negative. That two areas were connected to the voltage stabilisator through short wires. Whole construction with bar itself was rotating during the clock work. The solution was simple without the necessity of additional resources, but had a few crucial drawbacks which induced to change the solution for the last one described in next section. First disadvantage was uneven surface what causes power cut for a quick moment, but enough to reset the microcontroller. It was taking a few minutes to manipulate with wires and the copper surface in order to prepare the device to work. Second thing was noise, which could potentially disqualify a project for longer use. The last disadvantage was the wires and copper were just scraped with time.

<a name="contactless" />

#### 3.2.3 Contactless power supply
Current solution is contactless power supply. Basing on the Farraday low changable magnetic field generates changable electric field and vice versa it is possible to create contactless charger. The device has one solenoid as a source where the magnetic field is generating by changable electric field and second one where that magnetic field induct electric field with some voltage. That field is changable so on the board there is some voltage stabilisator and rectifier. That solenoids have exposed two ends of the wire which are connected to the charger (generator) and device which is supposed to be charged (bar). The solution has a lot of benefits and first of all it does not affect in any case the speed of engine. Second thing there are not any noise, the device is not damaged with time as a contact power supply and is available in shop for example here https://www.dfrobot.com/index.php?route=product/product&product_id=1284#.VsMaGuaGXHZ (photo by dfrobot).

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/charger_1.jpg" width="700" />
</p>

On the picture below is presented the mounted contactless charger - the construction is a bit sophisticated.
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/charger_2.JPG" width="700" />
</p>

<a name="bar" />

### 3.3 Bar
Here are some photos of the bar with soldered elements. On the bottom left stm32 microcontroller. 
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/pcbs.JPG" width="900" />
</p>

<a name="driver" />

### 3.4 Driver
Here is photograph of mounted and soldered pcb with bldc driver.
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jakubwieczorek/spectral_clock/driver.JPG" width="900" rotate="90" />
</p>