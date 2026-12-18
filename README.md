# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 11-12-2026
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
KK.html

<html>
<head>
    <title>EMOJI</title>
    <link rel="stylesheet" href="DF.css">
</head>
<body>
    <h2>EMOJI</h2>
    <canvas id="myCanvas" width="300" height="500"></canvas>
    <script src="sc.js"></script>
</body>
</html>


DF.css

body {
    height: 100vh;
    margin: 0;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: rgba(0, 0, 0);
}
h2 {
    color: #ff0000;
}
canvas {
    background: white;
    border: 2px solid black;
    border-radius: 8px;
}


sc.js

const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
ctx.beginPath();
ctx.arc(150, 150, 100, 0, Math.PI * 2);
ctx.fillStyle = "yellow";
ctx.fill();
ctx.strokeStyle = "black";
ctx.lineWidth = 5;
ctx.stroke();
ctx.beginPath();
ctx.arc(115, 120, 10, 0, Math.PI * 2);
ctx.fillStyle = "black";
ctx.fill();
ctx.beginPath();
ctx.arc(185, 120, 10, 0, Math.PI * 2);
ctx.fill();
ctx.beginPath();
ctx.arc(150, 150, 50, 0, Math.PI);
ctx.strokeStyle = "black";
ctx.lineWidth = 5;
ctx.stroke();
ctx.font = '20px Arial';
ctx.fillStyle='red';
ctx.fillText('THESHWIN P S - (26005632)', 45, 420);
ctx.stroke();

```

## OUTPUT

<img width="827" height="606" alt="Screenshot 2026-12-17 194314" src="https://github.com/user-attachments/assets/15e32414-9a4f-45d9-a973-527e8cc2d39c" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
