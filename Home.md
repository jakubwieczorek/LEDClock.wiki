
## Technology
The main question is how to build that clock and basing on which technology do that. I've choosen stm32 microcontroller and hal library,
because in my opinion there are the best at this time with huge power and capabilities and quite small price. To display fluent view there is need
to have speed described in introduction. Bldc motors have speed on level tens of thousands ratios per minute, but controling
that engines is sophisticated. Anyway I decided to use them. Leds are simple 20mA current leds. There is a very big problem with power supply, 
because that leds will turn with huge speed and the current is necessary to supply them all the time. There is 3 possibilities to solve it:
1. contact power supply
2. induction supply
3. place a battery at the bar

All of them have advantages and no. Contact power is simple but the friction will slow down motor. Induction is smart and good idea, but quite difficult to
built, because of stabilization the power and magnets which can have influence for motor again. There option is very expensive, because that clock will 
eat a lots of power.

I've chosen contanct power supply.
