# T5x - Arduino based RC Transmitter

The initial intention for creating that project was to have a small compact RC transmitter compatible with Frsky. In the german speaking forum [fpv-community.de](http://fpv-community.de) a forum member shared his experience with the [Hobbyking Turnigy 5x Transmitter](http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=43854)  
![Hobbyking Turnigy 5x](http://www.hobbyking.com/hobbyking/store/catalog/43854.jpg)

which comes actually very cheap, but proprietary.
There was also another project by the same guy (Der-Frickler) where he was using [Arduino RC Library](http://sourceforge.net/projects/arduinorclib/) to create a little [compact Frsky transmitter](http://der-frickler.net/technik/9xown#simu_tx).

Well, now the idea was to bring both things together, since the Turnigy 5x has a very reasonable good hardware, is quite compact (~30% smaller than a standard transmitter) while still providing plenty of space for hacking inside.

## Hardware Mainboard
The next step to get this was a PCB design that can be used as a direct replacement of the original T5x Mainboard. 

The mainboard - called 'Turnigy 5x Arduino RcLib Hacking Mainboard' - is prepared to take an Arduino Nano and some other components, still quite easy and quick to be soldered and remaining cost effecient.

Check the [hardware page](Hardware) for more details.

## Software features
- FrSky compatibility, but should be simply replaceable with Spektrum DSM or others
- 8 channels
- supporting Frsky-Telemetry
- Transmitter Voltage Sensor
- Buzzer
- LED
- 2 3-pos Switches
- 1 2-pos Switch
- 1 potentiometer
- 3 model profiles to be chosen from providing dedicated model related parameters like EXPO/DR-settings, voltage alarm levels, etc. 
- 3 flight modes configurable for each model profile.
- flight timer with signaling every minute, last ten seconds and target time reached
- silent mode (disabling buzzer and use LED instead)
- free configurable channel layout for each model profile

currently the software supporting the above claims approx. 11kByte keeping enough space left for extensions like for instance an I2C-Display or whatever other ideas might come up.

PLANNED: 
- support for low-cost voice module to realize voice announcements for selected model, telemetry warnings, flight modes, etc.
- more flight modes by combining 3-pos/2-pos switches with an optional virtual fligh mode channel. E.g. APM/Arducopter is using one channel for switching between 6 different flight modes
- more model profiles. combining both 3-pos switches can easily make 9 model profiles to select.