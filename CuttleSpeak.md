[Awesome Adafruit Documentation](https://learn.adafruit.com/adafruit-neopixel-uberguide?view=all)

Electronics:
The Neopixel ring takes 5V optimally. A 1000uF capacitor should go between the power and ground of the Neopixel. The Arduino and Neopixel should share a ground. There should also be a 470 Ohm (in that general range) resistor between the Arduino’s input pin and the input connection on the Neopixel.


![](https://cdn-learn.adafruit.com/assets/assets/000/030/892/original/leds_Wiring-Diagram.png?1456961114)

I am currently using the ISIM 5V power supply and a breadboard for the power connections.

Software Setup
I am using the Adafruit library for controlling the Neopixel. You can find this basic setup in the documentation as well as the example sketches in the Adafruit library.
The most important thing to do is to make sure that you set the pixels to the right type. The Neopixels Cuttlespeak is using are RGBW, so you must make sure to pass `NEO_RGBW + NEO_KHZ800` into the pixels declaration. Otherwise, it has problems accessing all of the pixels (ie you set the NUM_PIXELS to 12, but it associates every fourth pixel with two different addresses).

```
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_RGBW + NEO_KHZ800);
```
