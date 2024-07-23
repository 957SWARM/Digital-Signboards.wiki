## Drawing Using Commands
(For a full list of drawing commands with this LED Matrix board, check out [the official documentation](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/library).)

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

## Drawing using arrays
Drawing using commands can be tedious and time-consuming. A way to make this 
