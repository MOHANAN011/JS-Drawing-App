# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 02-12-2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
"""
<!DOCTYPE html>
<html>
    <head>
        <title>canvas</title>
        <style>
            canvas {
                border: 2px solid black;
                background-color: white;
                display: block;
                margin-top: 10px;
            }
        </style>
    </head>
    <body>
        <select id="shape">
            <option value="Line">Line</option>
            <option value="Rectangle">Rectangle</option>
            <option value="Circle">Circle</option>
        </select>

        <canvas id="canvas" height="500" width="500"></canvas>

        <script>
            let canvas = document.getElementById("canvas");
            let ctx = canvas.getContext("2d");
            let x, y;

            canvas.addEventListener("mousedown", function(e) {
                x = e.offsetX;
                y = e.offsetY;
            });

            canvas.addEventListener("mouseup", function(e) {
                let endx = e.offsetX;
                let endy = e.offsetY;
                let shape = document.getElementById("shape").value;

                if (shape === "Line") {
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(endx, endy);
                    ctx.stroke();
                } else if (shape === "Rectangle") {
                    ctx.beginPath();
                    ctx.strokeRect(x, y, endx - x, endy - y);
                } else if (shape === "Circle") {
                    let radius = Math.sqrt(Math.pow((endx - x), 2) + Math.pow((endy - y), 2));
                    ctx.beginPath();
                    ctx.arc(x, y, radius, 0, Math.PI * 2);
                    ctx.stroke();
                }
            });
        </script>
    </body>
</html>
"""


## OUTPUT
![alt text](<Screenshot 2026-12-03 000343.png>)

![alt text](<Screenshot 2026-12-03 000407.png>)

![alt text](<Screenshot 2026-12-03 000417.png>)

![alt text](<Screenshot 2026-12-03 000448.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
