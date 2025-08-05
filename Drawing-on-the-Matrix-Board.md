## Sketching Your Image
Drawing the picture before programming speeds up the tedious drawing process. Two free websites that allows the programmer to get a great visual representation of an image before it's drawn are [Pixilart.com](https://www.pixilart.com/draw) and [Piskelapp.com](https://www.piskelapp.com/p/create/sprite/). Both are essentially the same apps, but with different workflows that benefit different people. There are probably other, more professional programs that can accomplish this better, but this is the best one I found. I will be walking through drawing using Pixelart, but instructions will be similar for every pixel art app.

**Drawing using Pixilart (or a similar app) is recommended for drawing with commands and required for drawing using arrays.**

To draw using Pixilart:
- Go to https://www.pixilart.com/draw
- Go to “File” in the top left corner
- Select “Resize Drawing”
- Change the dimensions to match your board (The LED board we use is 2 16x32 boards laid horizontally next to each other, so the dimensions would be 16x64) 
- Use the bucket tool to color everything black, since black is the default color of your board—if a light is black, the light is completely off.
- Draw the picture you want

**If drawing using commands:** When you’ve finished your drawing, check the coordinates in the “Options" tab on the left-hand side of the screen and transfer them over to your matrix command. Subtract one from both coordinates before plugging them in, as the origin in Pixilart is (1,1) while the LED matrix board's origin is (0,0). (If the coordinates in Pixilart say (4,7) the coordinates you plug in should be (3,6).)  

**If drawing using arrays:** Go to "File" in the top left corner, select "Export/Download", and hit "Download .png". The .png image you get is what you will put in the array converter.

To find the color of a pixel, go to the “Colors” tab and select the color you want by using the Color Picker Tool. The tab will give you the RGB values of said color. 

**YOU DO NOT NEED TO PUBLISH YOUR ART TO PIXILART TO SAVE THE DRAWING!** Download the image as a .png or .pixil and then import the file when you want to work on it again if you don't want to create an account or publish your work.



## Drawing Using Commands
(For a full list of drawing commands with this LED Matrix board, check out [the official documentation](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/library).

Here is the pixel drawing command:
```
matrix.drawPixel(x,y, matrix.color565(R,G,B));	//draws the pixel
matrix.show(); 	//shows the pixel
```
The origin (0,0) is the top left corner pixel, and an increase in Y value lowers the pixel position. For example, if you wanted to draw a red dot three right and two down from the origin, you would write:
```
matrix.drawPixel(3,2, matrix.color565(255,0,0)); //draws a red pixel at (3,2)
matrix.show(); //shows the pixel
```
There is also a command for drawing lines as opposed to individually programming every pixel. This saves a lot of time.
```
matrix.drawLine(x1,y1,x2,y2, matrix.color565(R,G,B));	//draws the line
matrix.show();	//shows the line
```
Another time-saving method you can implement with drawings that have diverse colors is to use variables that define the R, G, and B values before you start drawing. This allows you to easily identify what color your working with as well as just copy/paste the drawLine command without worrying about the specific color.

```
 R = 255; 
 G = 0;
 B = 0;  //makes all colors the RGB value
matrix.drawLine(4,1,4,8, matrix.color565(R, G, B)); //draws the red triangle from the FRC logo
matrix.drawLine(3,4,3,12, matrix.color565(R, G, B));
matrix.drawPixel(6,1, matrix.color565(R,G,B));
matrix.drawLine(4,0,5,0, matrix.color565(R, G, B));
matrix.drawLine(7,12,8,11, matrix.color565(R, G, B));
matrix.drawLine(2,9,2,12, matrix.color565(R, G, B));
matrix.drawLine(4,11,7,11, matrix.color565(R, G, B));
matrix.drawLine(4,12,6,12, matrix.color565(R, G, B));
matrix.drawLine(7,10,8,10, matrix.color565(R, G, B));
matrix.drawLine(10,9,11,9, matrix.color565(R, G, B));
matrix.drawLine(11,6,11,8, matrix.color565(R, G, B));
matrix.drawLine(10,5,10,6, matrix.color565(R, G, B));
matrix.drawLine(9,4,9,5, matrix.color565(R, G, B));
matrix.drawLine(8,3,8,4, matrix.color565(R, G, B));
matrix.drawLine(5,1,5,3, matrix.color565(R, G, B));
matrix.drawLine(7,2,7,3, matrix.color565(R, G, B));
matrix.drawLine(6,2,6,3, matrix.color565(R, G, B));
matrix.show(); 	//shows everything drawn 
```
## Animating Using Commands

To create an image that can move linearly, use variables in a for() loop. For example, here is code for a triangle that moves back and forth:

```
 for (uint8_t x = 0; x < 19; x++) {		//This for loop makes the triangle move right until it moves 19 pixels.


    matrix.drawLine(0 + x, 1, 0 + x, 14, matrix.color565(0, 255, 0));  
    matrix.drawLine(0 + x, 1, 13 + x, 14, matrix.color565(255, 0, 0));
    matrix.drawLine(0 + x, 14, 13 + x, 14, matrix.color565(0, 0, 255));
    matrix.drawPixel(0 + x, 1, matrix.color565(255, 255, 0)); 
    matrix.drawPixel(13 + x, 14, matrix.color565(255, 0, 255));
    matrix.drawPixel(0 + x, 14, matrix.color565(0, 255, 255));
    matrix.show();
    matrix.drawLine(0 + x, 1, 0 + x, 14, matrix.color565(0, 0, 0));  //These are black lines that “erase” the previous frame drawn
    matrix.drawLine(0 + x, 1, 13 + x, 14, matrix.color565(0, 0, 0));
    matrix.drawLine(0 + x, 14, 13 + x, 14, matrix.color565(0, 0, 0));
    matrix.drawPixel(0 + x, 1, matrix.color565(0, 0, 0)); 
    matrix.drawPixel(13 + x, 14, matrix.color565(0, 0, 0));
    matrix.drawPixel(0 + x, 14, matrix.color565(0, 0, 0));
    matrix.show();
  }
  for (uint8_t x = 0; x < 19; x++) {		//This loop makes the triangle go left until it moves 19 pixels.
    matrix.drawLine(18 - x, 1, 18 - x, 14, matrix.color565(0, 255, 0)); 
    matrix.drawLine(18 - x, 1, 32 - x, 14, matrix.color565(255, 0, 0));
    matrix.drawLine(18 - x, 14, 32 - x, 14, matrix.color565(0, 0, 255));
    matrix.drawPixel(18 - x, 1, matrix.color565(255, 255, 0));  
    matrix.drawPixel(32 - x, 14, matrix.color565(255, 0, 255));
    matrix.drawPixel(0 - x, 14, matrix.color565(0, 255, 255));
    matrix.show();
    matrix.drawLine(18 - x, 1, 18 - x, 14, matrix.color565(0, 0, 0));  
    matrix.drawLine(18 - x, 1, 32 - x, 14, matrix.color565(0, 0, 0));
    matrix.drawLine(18 - x, 14, 32 - x, 14, matrix.color565(0, 0, 0));
    matrix.drawPixel(18 - x, 1, matrix.color565(0, 0, 0));  
    matrix.drawPixel(32 - x, 14, matrix.color565(0, 0, 0));
    matrix.drawPixel(0 - x, 14, matrix.color565(0, 0, 0));
    matrix.show();
  }
```

Having the ability to move a picture off or on the screen can make transitions into another picture look more satisfying.

## Drawing Using Arrays
Drawing using commands can be tedious and time-consuming. A way that was theoretically faster was to write a program that converted image files into C arrays. Turns out, Github user notisrac had already made a tool that does exactly this and much more! Huge thanks to notisrac for saving me and potentially others a lot of time that would have been spent programming each line and pixel.

Here's how you do it:
- Go to [notisrac's File to C style array converter](https://notisrac.github.io/FileToCArray/)

- Press "Choose File" and upload the image you want to put on your LED board

- Change the data type from "int" to "byte". Your conversion settings should look like this:

![image](https://github.com/user-attachments/assets/128148d5-e839-4e04-8c1e-4045a1ca739a)

- Press convert, copy the output, and paste it into your program. Here is an example of what the output should be similar to, in the form of my recreation of the 2024 FRC "Crescendo" logo:

```
#define CRESCENDO_HEIGHT 16
#define CRESCENDO_WIDTH 64

// array size is 3072
static const byte crescendo[] PROGMEM  = {
  0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000500, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000400, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000300, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000200, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000300, 0x4caf50, 0x000000, 0x000000, 0x4cac50, 0x000300, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000500, 0x000000, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000300, 0x4cac50, 0x000300, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000300, 0x4cac50, 0x000300, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000600, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x000200, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4cac50, 0x4cae50, 0x4cae50, 0x4cae50, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000300, 0x4cac50, 0x000300, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000200, 0x000000, 0x4caf50, 0x000300, 0x000000, 0x000000, 0x000000, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4caf50, 0x4caf50, 0x000300, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4caf50, 0x000300, 0x000000, 0x4caf50, 0x000000, 0x4cac50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000300, 0x000000, 0x4cac50, 0x000300, 0x4cac50, 0x000400, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x4cac50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000300, 0x000000, 0x4cac50, 0x000300, 0x4cac50, 0x000400, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000200, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000300, 0x4caf50, 0x000300, 0x000000, 0x4cab50, 0x000300, 0x4cac50, 0x000400, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x000000, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x000100, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000300, 0x000000, 0x000000, 0x000000, 0x000000, 0x4cac50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x000000, 0x4caf50, 
  0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50, 0x4caf50
};
```
Make sure to put anything that starts with `#define` at the beginning of the code, and that the first character after #define is NOT a number.

- Write the following code to decompile, show, and draw the array: 

```
//WRITE THE FOLLOWING BEFORE YOUR ARRAY: 

int xval; //used to track x position for array
int yval; //used to track y position for array
int indx; //used to track position in an array

struct RGB colorConverter(int hexValue) {
  struct RGB rgbColor;
  rgbColor.r = ((hexValue >> 16) & 0xFF);  // Extracts the RR hex
  rgbColor.g = ((hexValue >> 8) & 0xFF);   // Extracts the GG hex
  rgbColor.b = ((hexValue) & 0xFF);        // Extracts the BB hex
  return rgbColor;
}

//WRITE THE FOLLOWING AFTER YOUR ARRAY:

  for (int xval = 0; xval < [WIDTH]; xval++){     //This for loop goes through every x position once until the width is reach. Replace [WIDTH] with your LED board's width.
    for (int yval = 0; yval < [HEIGHT]; yval++){     //Same thing as above but with your y value/height.
      int idx = [WIDTH] * yval + xval;     //This finds the location of the hex value it's going to draw by multiplying the width of the LED by the current y value and adding it to the current x value. For example, if it needs to find the 34th hex value on a 16x32 board, yint will be 1 and xint will be 2. The width of the board is 32. 32 * 1 + 2 is 34, making idx equal to the hex it needs to find.
      int hex = [ARRAY_NAME] [idx];  //This grabs the hex value it needs to find by plugging in "idx" into the array. Replace [ARRAY_NAME] with the name of your array. For example, if it needs to find the 34th hex value on a 16x32 board, it it will plug "idx" (which equals 34 because of the previous line) into the array and grab the 34th value, which is the 34th hex value.
      RGB color = colorConverter(hex); 
      matrix.drawPixel(xval, yval, matrix.color565(color.r, color.g, color.b));     //Draws the pixel at the specified location with the help of the ColorConverter struct.  
    }   
  }     //these for loops are repeated until every x and y position is gone through and drawn. 
  matrix.show();     //shows what was drawn.
```

Note that animating is possible using arrays, but it's extremely laggy and slow. I recommend animating it with commands.

## Do you have to re-write all of the code if you want to draw the image again?

Nope, thanks to free functions! Just define your drawing once and call the functions whenever you'd like.

Here's an example of that with command drawing:

```
void drawHeart() {
  R = 255;
  G = 0;
  B = 0;
  matrix.drawLine(1, 2, 1, 4, matrix.color565(R, G, B));
  matrix.drawPixel(2, 1, matrix.color565(R, G, B));
  matrix.drawPixel(2, 5, matrix.color565(R, G, B));
  matrix.drawPixel(3, 3, matrix.color565(R, G, B));
  matrix.drawPixel(3, 2, matrix.color565(R, G, B));
  matrix.drawPixel(3, 6, matrix.color565(R, G, B));
  matrix.drawPixel(4, 2, matrix.color565(R, G, B));
  matrix.drawPixel(4, 3, matrix.color565(R, G, B));
  matrix.drawPixel(4, 7, matrix.color565(R, G, B));
  matrix.drawLine(4, 0, 3, 0, matrix.color565(R, G, B));
  matrix.drawPixel(5, 1, matrix.color565(R, G, B));
  matrix.drawPixel(5, 8, matrix.color565(R, G, B));
  matrix.drawPixel(6, 7, matrix.color565(R, G, B));
  matrix.drawLine(7, 0, 6, 0, matrix.color565(R, G, B));
  matrix.drawPixel(7, 6, matrix.color565(R, G, B));
  matrix.drawPixel(8, 1, matrix.color565(R, G, B));
  matrix.drawPixel(8, 5, matrix.color565(R, G, B));
  matrix.drawLine(9, 2, 9, 4, matrix.color565(R, G, B));
  matrix.show();
}
```

Now whenever you write "drawHeart();" it will call this function and draw the commands, instead of you having to paste all of that code.

Here is an example of this with an array. Note that the array this is referring to is the Crescendo array from earlier, and that the color converter struct code and x_int, y_int, and inx all need to be defined beforehand.

```
void drawCrescendo(){
  for (int xval = 0; xval < 64; xval++){
    for (int yval = 0; yval < 16; yval++){
      int idx = 64 * yval + xval;
      int hex = CRESCENDO[idx];
      RGB color = colorConverter(hex);
      matrix.drawPixel(xval, yval, matrix.color565(color.r, color.g, color.b));
      Serial.println(color.b);
    }
  }
  matrix.show();
}
```

Now whenever you write "drawCrescendo();" it will call this function and draw the array, instead of you having to paste all of that code.

Have fun drawing!