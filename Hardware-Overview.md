### LED Board
The LED board used is [Adafruit's Medium 16x32 RGB LED matrix panel](https://www.adafruit.com/product/420). The current robot uses two 16x32 boards chained together to make a 16x64 board.

### Microcontroller board
The code is written entierley in C++ using the Arduino IDE and used to use [Adafruit's METRO M0 Express](https://www.adafruit.com/product/3505) board. The Metro was chosen because of its ability to create smoother animations with no flickering due to a process known as double buffering. Double buffering allows the Metro to be capable of having the current state of the board loaded, as well as a second state set ready to go at the same time. This means it can transition to the new state instantly, allowing for seamless transitions. Other common models of Arduinos, notably the Arduino Uno, do not have enough RAM to double buffer, and therefore have to clear the board and draw the new screen (as it can only load one state at a time). This creates a flicker when changing the boards, which is far from ideal when trying to make smooth animations.

The board ended up being switched to a cheaper and more powerful option: the [Adafruit Feather RP2040](https://www.adafruit.com/product/4884). This board is based off of the low-priced Rasberry Pi Pico RP2040 rather than an Arduino. This gives it more power and capabilities while maintaining a lower price, and can still be programmed in the Arduino IDE thanks to [great unofficial support](https://learn.adafruit.com/rp2040-arduino-with-the-earlephilhower-core).

### Shield
A simple solution to the wiring process was getting [Adafruit's RGB Matrix Shield for Arduino](https://www.adafruit.com/product/2601) and attaching it to the Metro.

### Protection
Quarter inch plexiglass is glued on the Bling Boards to provide a layer of protection.