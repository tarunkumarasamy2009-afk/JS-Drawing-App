# Ex07 Smiley Drawing using HTML5 Canvas
## Date:29/11/2026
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
```
<html>
<head>
    <title>Smiley Face</title>

    <style>
        body {
            font-family: Arial;
            background-color: #f0f4f8;
            text-align: center;
            padding-top: 50px;
        }

        h2 {
            color: #333;
        }

        canvas {
            background-color: white;
            border: 2px solid black;
            border-radius: 10px;
        }
    </style>
</head>

<body>

    <h2>Smiley Face Using HTML5 Canvas</h2>

    <canvas id="myCanvas" width="300" height="300"></canvas>

    <script>

        // Get canvas element
        let canvas = document.getElementById("myCanvas");
        let ctx = canvas.getContext("2d");

        // Draw face
        ctx.beginPath();
        ctx.arc(150, 150, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.strokeStyle = "black";
        ctx.lineWidth = 3;
        ctx.stroke();

        // Draw left eye
        ctx.beginPath();
        ctx.arc(115, 120, 10, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Draw right eye
        ctx.beginPath();
        ctx.arc(185, 120, 10, 0, 2 * Math.PI);
        ctx.fill();

        // Draw smiling mouth
        ctx.beginPath();
        ctx.arc(150, 145, 55, 0, Math.PI);
        ctx.strokeStyle = "black";
        ctx.lineWidth = 4;
        ctx.stroke();

    </script>

</body>
</html>
```




## OUTPUT
<img width="667" height="328" alt="Screenshot 2026-12-08 082608" src="https://github.com/user-attachments/assets/5f8ef34e-f5e1-42fb-b437-17b8014250c1" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
