[Awesome Adafruit Documentation](https://learn.adafruit.com/adafruit-neopixel-uberguide?view=all)

Electronics:
The Neopixel ring takes 5V optimally. A 1000uF capacitor should go between the power and ground of the Neopixel. The Arduino and Neopixel should share a ground. There should also be a 470 Ohm (in that general range) resistor between the Arduino’s input pin and the input connection on the Neopixel.


![](https://cdn-learn.adafruit.com/assets/assets/000/030/892/original/leds_Wiring-Diagram.png?1456961114)

I am currently using the ISIM 5V power supply and a breadboard for the power connections.

```arduino
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_RGBW + NEO_KHZ800);
```
When setting up the software, these neopixels have RGBW lights, so you must set 
