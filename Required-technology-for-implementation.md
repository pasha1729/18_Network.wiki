
***

### Create a table of problems and submitters in the DB.

***

![](https://github.com/pasha1729/18_Network/blob/master/DB.png)

***

### Use OCR (Optical Character Recognition)

***
**We use a library named Tesseract, one of the OCRs. This allows you to easily check the internal text of the image in string form when you insert a specific image.**

![](https://github.com/pasha1729/18_Network/blob/master/OCR%20example.png)


***
### PAINT Function (PALETTE)
***
![](https://github.com/pasha1729/18_Network/blob/master/palette.png)

***

### A. Canvas settings
a. We added a mouse listener to the constructor to get the coordinates of the mouse or to receive mouse movement.

b. When the canvas repaint () with a JPanel, the paintComponent (Graphics g) {} method is executed automatically. I used that point to repaint you when you need to draw several values ​​from the mouse listener.

c. A parameter called Graphics g is used to select and draw a color, which acts like a pen. Furthermore, 2DGraphics has been able to pick up thickness and fill color, so we use this function to do paintComponent (Graphics g).
 
 

### B. Configuring paintComponent

a. The paintComponent is divided into two parts, one for drawing out the stored objects in the stack shape one by one, and the afterglow drawing part for drawing the situation at the time of dragging.

b. When Repaint progresses, first determine the color and thickness of the graphics using myfillcolor and thick information stored in the object extracted from the shape, and fill and draw each case. Repeat this process until the end of the stack.

c. It then repaint () each time the mouse is dragged and proceeds to draw the afterimage using the information it sends.
 
### C. Mouse Listener Configuration

a. MyMouseListener has a parent function MouseAdapter and implements MouseMotionListener to override abstract methods (mouseDragged and mouseMoved).

 b. First, when the mouse is pressed, the following process is performed depending on what the current option is.

   i. If the option is DEFAULT, it will be possible to move the shape. If there is a shape at the point where the mouse is pressed, the most recent shape information is stored in an object named tempshape. And when the dragged state is reached, the figure can be moved as much as moving the mouse.

   ii. If the option is one of the shapes, we create an object called newshape, which allows us to contain the necessary information through the dragging and pressing process.

 c. The drawing process was as follows. Each process creates an object named newshape when the mouse is pressed, and sets newshape to the stack shape after the process is finished.

   i. The line was started when it was pressed, end point was released, and it was drawn using the drawline method.

   ii. The rectangle and circle were marked as start when pressed and end as the end point. If the end value is less than start, width and height are negative, so we set the start point to the upper left corner of the four corners and the width and height using math.abs. The methods used to draw are drawRect, drawOval.

   iii. The polyline ends when you save the point each time it is pressed and press the right mouse button at the end. The method used is drawPolyline.

   iv. Sketch proceeded with dragging. Every time I drove, I received information about the dots and proceeded to drawLine each time.