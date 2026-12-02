# Ex07 Smiley Drawing using HTML5 Canvas
## Date:02/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
Step 1: Project Title

Simple Drawing Application.

Step 2: Description

To design and develop a simple drawing application using HTML Canvas, CSS, and JavaScript. It allows users to draw freely using different colors and brush sizes.

Step 3: Objectives
1. To create a digital drawing application.
2. To draw using a mouse.
3. To select different colors.
4. To change brush sizes.
5. To erase and clear drawings.
Step 4: Technologies Used
1. HTML
2. CSS
3. JavaScript
4. HTML Canvas
Step 5: Features
1. Drawing Canvas.
2. Color Selection.
3. Brush Size Adjustment.
4. Eraser Option.
5. Clear Canvas.
6. Interactive Drawing Interface.
Step 6: Tools Used
1. Pencil Tool.
2. Eraser Tool.
3. Color Picker.
4. Brush Size Control.
5. Clear Button.
Step 7: Expected Output

A simple drawing webpage where users can draw, select colors, adjust brush sizes, erase, and clear their artwork.

## PROGRAM

<!DOCTYPE html>
<html>
<head>
    <title>Drawing Application</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background-color: lightblue;
        }

        h1 {
            color: darkblue;
        }

        .tools {
            margin: 20px;
        }

        canvas {
            background-color: white;
            border: 2px solid black;
            cursor: crosshair;
        }

        button, input {
            margin: 5px;
            padding: 8px;
        }
    </style>
</head>

<body>

<h1>My Drawing Application</h1>

<div class="tools">

    Color:
    <input type="color" id="color" value="#000000">

    Brush Size:
    <input type="range" id="size" min="1" max="30" value="5">

    <button onclick="erase()">Eraser</button>
    <button onclick="clearCanvas()">Clear</button>

</div>

<canvas id="canvas" width="600" height="350"></canvas>

<script>
    const canvas = document.getElementById("canvas");
    const ctx = canvas.getContext("2d");

    let drawing = false;
    let erasing = false;

    canvas.addEventListener("mousedown", startDrawing);
    canvas.addEventListener("mousemove", draw);
    canvas.addEventListener("mouseup", stopDrawing);
    canvas.addEventListener("mouseleave", stopDrawing);

    function startDrawing(e) {
        drawing = true;
        ctx.beginPath();
        ctx.moveTo(e.offsetX, e.offsetY);
    }

    function draw(e) {
        if (!drawing) return;

        ctx.lineWidth = document.getElementById("size").value;
        ctx.lineCap = "round";

        ctx.strokeStyle = erasing
            ? "white"
            : document.getElementById("color").value;

        ctx.lineTo(e.offsetX, e.offsetY);
        ctx.stroke();
    }

    function stopDrawing() {
        drawing = false;
    }

    function erase() {
        erasing = !erasing;
    }

    function clearCanvas() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        erasing = false;
    }
</script>

</body>
</html>



## OUTPUT


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/40421be4-9ecd-4f36-853e-ee60343d691b" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
