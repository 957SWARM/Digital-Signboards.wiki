## Sketching Your Image
Drawing the picture before programming it speeds up the tedious drawing process. A free website that allows the programmer to get a great visual representation of the image before it's drawn is [Pixilart.com](https://www.pixilart.com/draw). There are probably other, more professional programs that can accomplish this better, but this is the best one I found. 

**Drawing using Pixilart (or a similar app) is recommended for drawing with commands and required for drawing using arrays.**

To draw using Pixilart:
- Go to https://www.pixilart.com/draw
- Go to “File” in the top left corner
- Select “Resize Drawing”
- Change the dimensions to match your board (The LED board 957 uses is 2 16x32 boards laid horizontally next to each other, so the dimensions would be 16x64) 
- Use the bucket tool to color everything black, since black is the default color of your board—if a light is black, the light is completely off.
- Draw the picture you want

If drawing using commands, when you’ve finished your drawing, check the coordinates in the “Options" tab on the left-hand side of the screen and transfer them over to your matrix command. Subtract one from both coordinates before plugging them in, as the origin in Pixilart is (1,1) while the LED matrix board's origin is (0,0). (If the coordinates in Pixilart say (4,7) the coordinates you plug in should be (3,6).)  

If drawing using arrays, go to "File" in the top left corner, select "Export/Download", and hit "Download .png". The .png image you get is what you will put in the array converter.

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
-Go to [notisrac's File to C style array converter](https://notisrac.github.io/FileToCArray/)
-Press "Choose File" and upload the image you want to put on your LED board
-
 