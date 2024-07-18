## Drawing Using Commands
(For a full list of drawing commands with this LED Matrix board, check out [this site](https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/library).)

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
